# PT.PM (PT Pattern Matching Engine)

## Documentation

* API  ([ru](Russian/API.Russian.md))
* [Command Line Interface (CLI) parameters](CLI.md) ([ru](Russian/CLI.Russian.md))
* [DSL Description and Examples of Patterns](DSL.md) ([ru](Russian/DSL.Russian.md))

## Articles

* [Theory and Practice of Source Code Parsing with ANTLR and Roslyn](https://github.com/PositiveTechnologies/PT.Doc/tree/master/Articles/Theory-and-Practice-of-source-code-parsing-with-ANTLR-and-Roslyn/English.md) ([ru](https://github.com/PositiveTechnologies/PT.Doc/tree/master/Articles/Theory-and-Practice-of-source-code-parsing-with-ANTLR-and-Roslyn/Russian.md))
* [Tree structures processing and unified AST](https://github.com/PositiveTechnologies/PT.Doc/tree/master/Articles/Tree-structures-processing-and-unified-AST/English.md) ([ru](https://github.com/PositiveTechnologies/PT.Doc/tree/master/Articles/Tree-structures-processing-and-unified-AST/Russian.md))
* [Pattern language for a universal signature-based code analyzer](https://github.com/PositiveTechnologies/PT.Doc/tree/master/Articles/Pattern-language-for-a-universal-signature-based-code-analyzer/English.md) ([ru](https://github.com/PositiveTechnologies/PT.Doc/tree/master/Articles/Pattern-language-for-a-universal-signature-based-code-analyzer/Russian.md))

## Projects Description

* Creating an AST from the source code and converting this parse tree to UST 
(C\#, Java, PHP, PL/SQL, T-SQL, and JavaScript are implemented).
* PT.PM.CSharpParseTreeUst for C\#- and ASP.NET files (.aspx, .ascx, etc.).
	* PT.PM.JavaParseTreeUst
	* PT.PM.PhpParseTreeUst
	* PT.PM.SqlParseTreeUst (for PL/SQL and T-SQL)
	* PT.PM.JavaScriptParseTreeUst
* DSL processing:
	* PT.PM.Patterns
	* PT.PM.Dsl
* UST preprocessing:
	* PT.PM.UstPreprocessing
* Patterns and UST matching:
	* PT.PM.Patterns
	* PT.PM.Matching

Other projects:

* PT.PM.Common is an helper shared library.
* PT.PM.AntlrUtils are the helper methods for working with ANTLR
    grammars.
* PT.PM is a common workflow (combining work steps, their timing).
* PT.PM.Cli is used for interaction with a console. Also it contains
   an implementation of loggers.
* PT.PM.Prebuild is a utility for creating parsers from ANTLR grammars
    that takes into consideration the changes in the grammars files.
* PT.PM.PatternEditor is an editor for creating and checking the user
    patterns. This GUI can be used to check the correctness of grammars
    and parsing algorithms, convert and match an UST.

Unit tests for projects are located in the projects with similar names
containing the **.Tests** suffix:

* PT.PM.CSharpParseTreeUst.Tests
* PT.PM.CSharpAntlrParseTreeUst.Tests
* PT.PM.JavaParseTreeUst.Tests
* PT.PM.PhpParseTreeUst.Tests
* PT.PM.SqlParseTreeUst.Tests
* PT.PM.JavaScriptParseTreeUst.Tests
* PT.PM.Dsl.Tests
* PT.PM.UstPreprocessing.Tests
* PT.PM.Matching.Tests
* PT.PM.Tests
* PT.PM.Cli.Tests

Parsing and converting test scenarios are written for projects
downloaded from GitHub and cached in a local folder.

## Dependencies

* [FluentCommandLineParser](https://github.com/fclp/fluent-command-line-parser)
    is used for parsing command-line arguments.
* [Microsoft.CodeAnalysis
    (Roslyn)](https://github.com/dotnet/roslyn)is used for analyzing and
    parsing .NET-based languages (C\#).
* [ANTLR](http://www.antlr.org/) is used for parsing formal languages
    (Java, PHP, PL/SQL, T-SQL, JavaScript, and DSL).
* [Newtonsoft.Json](http://www.newtonsoft.com/json) is used for
    serialization/deserialization of JSON.
* [NLog](http://nlog-project.org/) is a logging system.
* [NUnit](http://www.nunit.org/) is a framework for working with unit
    tests.
* [Moq](https://github.com/Moq/moq4) is a framework for mocking
    objects in .NET.
* [Avalonia](https://github.com/AvaloniaUI/Avalonia) is a
    cross-platform .XAML-based NET UI framework.
* [Graphviz](http://www.graphviz.org/) is used for drawing tree
    structures and graphs.
