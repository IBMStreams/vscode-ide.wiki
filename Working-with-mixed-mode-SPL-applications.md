## What is a mixed-mode SPL application?

You often must parameterize application composition when you create parallel subgraphs, conditional segments, and variable length pipelines. The SPL compiler provides a Perl-based preprocessor for this purpose. SPL files that are authored with the preprocessor directives are named with the `.splmm` extension and are called mixed-mode SPL applications.

A `.splmm` file is a mixture of SPL and Perl code. The Perl code is used to generate SPL code that is based on the command-line parameters that are specified and the variables that are defined in the Perl code. Any Perl code that is used in a `.splmm` file is enclosed between one of the following two scoping pairs:

- `<% [Perl-code-here] %>`: This code is directly inserted into the Perl code generator that is derived from the `.splmm` file. Any print statements inside the scoping pairs generate SPL code that ends up in the generated `.spl` file.
- `<%= [Perl-expression-here] %>`: This shorthand notation is for: `<% print [Perl-expression-here]; %>`. The shorthand notation automatically includes the print keyword and the trailing semicolon.

For more information, see [Mixed-mode SPL/Perl sources](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/perlsrc.html).

## Support for mixed-mode SPL applications

This extension provides support for `.splmm` files in *toleration* mode. This means:

- [IntelliSense](https://code.visualstudio.com/docs/editor/intellisense) (code completion, syntax problems, etc.) is *not* supported.
- Syntax highlighting is supported.  Note that all Perl code is colored in green.
- Builds and submissions from `.splmm` files are supported (similar to `.spl` files). See the available [commands](Commands#build).

To get started with developing a mixed-mode SPL application, simply open a `.splmm` file. Work with mixed-mode SPL files as you would with [SPL applications](Working-with-SPL-applications).