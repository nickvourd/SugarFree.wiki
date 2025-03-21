## About 

Calculates the entropy of a PE file and its sections.

## Usage

```
Calculates the entropy of a PE file and its sections

Usage:
  SugarFree info [flags]

Aliases:
  info, INFO, Info

Flags:
  -f, --file string     Set input file
  -h, --help            help for info
  -o, --output string   Save results to output file
```

## Examples

ℹ️ Use SugarFree to calculate the overall PE entropy and the entropy of its sections:

```
./SugarFree info -f <path_of_pe>
```

ℹ️ Use SugarFree to calculate the overall entropy of the PE file as well as the entropy of its sections, and save the output to a file:

```
./SugarFree info -f <path_of_pe> -o <path_of_output_file>
```
