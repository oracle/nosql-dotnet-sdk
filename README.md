# Documentation for the Oracle NoSQL Database .NET SDK

This is a README for the nosql-dotnet-doc branch of the
[Oracle NoSQL Database .NET SDK repository](https://github.com/oracle/nosql-dotnet-sdk). This branch uses the GitHub pages mechanism to publish documentation on GitHub.

## Building and Publishing Documentation

Generated documentation is published on
[GitHub](https://oracle.github.io/nosql-dotnet-sdk/) using the GitHub Pages
facility. Publication is automatic when changes are pushed to the
`nosql-dotnet-doc` branch of the
[Oracle NoSQL Database .NET SDK](https://github.com/oracle/nosql-dotnet-sdk)
repository.

To publish:

In these instructions <nosql-dotnet-sdk> is the path to a current clone from
which to publish the documentation and <nosql-dotnet-doc> is the path to
a fresh clone of the nosql-dotnet-doc branch (see instructions below).

1. clone the nosql-dotnet-doc branch of the SDK repository into <nosql-dotnet-doc>:

        git clone --single-branch --branch nosql-dotnet-doc https://github.com/oracle/nosql-dotnet-sdk.git nosql-dotnet-doc

2. Generate documentation from the SDK release tag with DocFX installed.

        $ cd <nosql-dotnet-sdk>
        $ docfx Documentation/docfx.json

3. Copy the generated site to the `nosql-dotnet-doc` checkout and remove
   stale generated files.

        $ cp -R <nosql-dotnet-sdk>/Documentation/_site/. <nosql-dotnet-doc>/

4. Review the site and the diff in the `nosql-dotnet-doc` checkout, then
   commit and push the documentation update.

        $ cd <nosql-dotnet-doc>
        $ git status --short
        $ git diff
        $ git add -A
        $ git commit
        $ git push origin nosql-dotnet-doc

The new documentation will automatically be published.
