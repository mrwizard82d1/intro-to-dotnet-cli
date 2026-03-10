# Notes on using `dotnet`

## Create a new solution

- Navigate to parent directory
- Create directory for project
- `dotnet new sln`

## Create a Visual Studio .gitignore filea

- `dotnet new gitignore`

Also `dotnet new .gitignore`

The help refers to a template type, but the "Template options:" section 
reports "(No options)"

NOTE: this command adds a Visual Studio / JetBrains .gitignore file in 
the **parent** directory of the directory in which the command was run.

## Getting help

Execute the `dotnet` command with the --help` option. For example,

`dotnet new --help`

The presenter using `-h`. I'm uncertain if this form is still available 
(or is available on a Mac).

## Create a new solution file

- `cd CliDemo` (if not in this directory already)
- `dotnet new sln` 

Since we did not specify a directory, this will create a solution with the 
same name as the **current directory**. 

## Create a console application

- `dotnet new console -o DemoApp`

If you want to create this application inside a source folder (`src`), use
`dotnet new console -o src/DemoApp` (my choice)

## Add newly created project to solution

- `dotnet sln add src/DemoApp`


