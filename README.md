# 修复v31.0版本的il2cpp的Il2CppCodeRegistration结构体的对齐失败问题

> 帮看一下问题，我的donet项目编译完后运行dump.bat来导出Unity符号，结果报错了，我用人写的工具可以正常dump，因此可以判断Unity二进制文件并没有被混淆的情况，原始文件是干净的，应该是代码问题，看看如何修改

## 修复完成

**Bug 根因：** Blue Archive Steam 用 Unity 2021.3.56f2（= il2cpp v31.0，不是 v31.1）。v31.0 的 `Il2CppCodeRegistration` **不包含** `unresolvedInstanceCallPointers` 和 `unresolvedStaticCallPointers`（Cpp2IL 源码确认：`[Version(Min = 29.1f, Max=31f)]`），但 Il2CppDumper 的 `[Version(Min = 29.1)]` 让 v31 也读了这两个字段，导致整个结构体偏移 16 字节，`invokerPointersCount` 读到垃圾值，触发 `OverflowException`。

**修复 1** — [Il2CppDumper/Il2Cpp/Il2CppClass.cs:50-57](vscode-webview://0g33afsh4vtoocm85eirbmsl04vmiqc3j79oi84bsaqlno69l5ur/Il2CppDumper/Il2Cpp/Il2CppClass.cs#L50-L57)：把这两个字段的版本注解改成 `[Version(Min = 29.1, Max = 30.99)] [Version(Min = 31.2)]`，让 v31.0 自动跳过它们（v31.1 留待以后支持）。

**修复 2** — [Il2CppDumper/Il2Cpp/Il2Cpp.cs:59-69](vscode-webview://0g33afsh4vtoocm85eirbmsl04vmiqc3j79oi84bsaqlno69l5ur/Il2CppDumper/Il2Cpp/Il2Cpp.cs#L59-L69)：移除原 heuristic 中"看到 `genericMethodPointersCount > limit` 就回退 16 字节"的错误逻辑——Blue Archive 真的就是有 50 万+ 个泛型方法指针。现在只在两个 count 都越界（明显对齐失败）时才回退。

**验证：** dump.bat 跑完，输出 109 个 DLL（含 30MB 的 `BlueArchive.dll`）、`dump.cs`、`script.json`，全部生成在 `Il2CppDumper/bin/Debug/net8.0/` 下（注意：`.\output` 目录需先创建，否则 Program.cs 会回退到 exe 所在目录）。

Memory 也已记录（[[bluearchive-il2cpp-version]]、[[cpp2il-reference-project]]），下次遇到类似版本差异问题可以直接对照

# Il2CppDumper

[![Build status](https://ci.appveyor.com/api/projects/status/anhqw33vcpmp8ofa?svg=true)](https://ci.appveyor.com/project/Perfare/il2cppdumper/branch/master/artifacts)

中文说明请戳[这里](README.zh-CN.md)

Unity il2cpp reverse engineer

## Features

* Complete DLL restore (except code), can be used to extract `MonoBehaviour` and `MonoScript`
* Supports ELF, ELF64, Mach-O, PE, NSO and WASM format
* Supports Unity 5.3 - 2022.2
* Supports generate IDA, Ghidra and Binary Ninja scripts to help them better analyze il2cpp files
* Supports generate structures header file
* Supports Android memory dumped `libil2cpp.so` file to bypass protection
* Support bypassing simple PE protection

## Usage

Run `Il2CppDumper.exe` and choose the il2cpp executable file and `global-metadata.dat` file, then enter the information as prompted

The program will then generate all the output files in current working directory

### Command-line

```
Il2CppDumper.exe <executable-file> <global-metadata> <output-directory>
```

### Outputs

#### DummyDll

Folder, containing all restored dll files

Use [dnSpy](https://github.com/0xd4d/dnSpy), [ILSpy](https://github.com/icsharpcode/ILSpy) or other .Net decompiler tools to view

Can be used to extract Unity `MonoBehaviour` and `MonoScript`, for [UtinyRipper](https://github.com/mafaca/UtinyRipper), [UABE](https://7daystodie.com/forums/showthread.php?22675-Unity-Assets-Bundle-Extractor)

#### ida.py

For IDA

#### ida_with_struct.py

For IDA, read il2cpp.h file and apply structure information in IDA

#### il2cpp.h

structure information header file

#### ghidra.py

For Ghidra

#### Il2CppBinaryNinja

For BinaryNinja

#### ghidra_wasm.py

For Ghidra, work with [ghidra-wasm-plugin](https://github.com/nneonneo/ghidra-wasm-plugin)

#### script.json

For ida.py, ghidra.py and Il2CppBinaryNinja

#### stringliteral.json

Contains all stringLiteral information

### Configuration

All the configuration options are located in `config.json`

Available options:

* `DumpMethod`, `DumpField`, `DumpProperty`, `DumpAttribute`, `DumpFieldOffset`, `DumpMethodOffset`, `DumpTypeDefIndex`
  * Whether to output these information to dump.cs

* `GenerateDummyDll`, `GenerateScript`
  * Whether to generate these things

* `DummyDllAddToken`
  * Whether to add token in DummyDll

* `RequireAnyKey`
  * Whether to press any key to exit at the end

* `ForceIl2CppVersion`, `ForceVersion`
  * If `ForceIl2CppVersion` is `true`, the program will use the version number specified in `ForceVersion` to choose parser for il2cpp binaries (does not affect the choice of metadata parser). This may be useful on some older il2cpp version (e.g. the program may need to use v16 parser on il2cpp v20 (Android) binaries in order to work properly)

* `ForceDump`
  * Force files to be treated as dumped

* `NoRedirectedPointer`
  * Treat pointers in dumped files as unredirected, This option needs to be `true` for files dumped from some devices

## Common errors

#### `ERROR: Metadata file supplied is not valid metadata file.`  

Make sure you choose the correct file. Sometimes games may obfuscate this file for content protection purposes and so on. Deobfuscating of such files is beyond the scope of this program, so please **DO NOT** file an issue regarding to deobfuscating.

If your file is `libil2cpp.so` and you have a rooted Android phone, you can try my other project [Zygisk-Il2CppDumper](https://github.com/Perfare/Zygisk-Il2CppDumper), it can bypass this protection.

#### `ERROR: Can't use auto mode to process file, try manual mode.`

Please note that the executable file for the PC platform is `GameAssembly.dll` or `*Assembly.dll`

You can open a new issue and upload the file, I will try to solve.

#### `ERROR: This file may be protected.`

Il2CppDumper detected that the executable file has been protected, use `GameGuardian` to dump `libil2cpp.so` from the game memory, then use Il2CppDumper to load and follow the prompts, can bypass most protections.

If you have a rooted Android phone, you can try my other project [Zygisk-Il2CppDumper](https://github.com/Perfare/Zygisk-Il2CppDumper), it can bypass almost all protections.

## Credits

- Jumboperson - [Il2CppDumper](https://github.com/Jumboperson/Il2CppDumper)
