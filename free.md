## About

Lowers the overall entropy of a PE file.

SugarFree uses two different techniques (strategies) to reduce the entropy of a PE file:

- `zero`: Appends null bytes (0x00) to the end of the file, increasing its size while lowering entropy.
- `word`: Appends random English words in byte format to the end of the file, increasing its size while lowering entropy.

## Usage

```
Lowers the overall entropy of a PE file

Usage:
  SugarFree free [flags]

Aliases:
  free, FREE, Free

Flags:
  -f, --file string       Set input file
  -g, --graph             Enable entropy graph
  -h, --help              help for free
  -s, --strategy string   Set strategy to apply (i.e., zero, word) (default "zero")
  -t, --target float      Set target entropy value to achieve (default 4.6)
```

## Examples

ℹ️ Use SugarFree to reduce the overall PE entropy with zero strategy:

```
./SugarFree free -f <path_of_pe> -t 3.8
```

ℹ️ Use SugarFree to reduce the overall PE entropy with word strategy:

```
./SugarFree free -f <path_of_pe> -s word
```

ℹ️ Use SugarFree to reduce the overall PE entropy with zero strategy and generate a graph of entropy reduction:

```
./SugarFree free -f <path_of_pe> -s zero -t 3.6 -g 
```
