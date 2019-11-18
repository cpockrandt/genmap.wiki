If any of your questions are not answered here, feel free to send an e-mail to `christopher.pockrandt [ÄT] fu-berlin.de`.

#### Which algorithm to choose for indexing?

First of all: Both algorithms will build the exact same index. GenMap offers two algorithms for suffix array construction (needed for building the FM index) with different resource requirements and running times.

In terms of running time Skew7 (`-A skew`) performs much better on repetitive data, but most of the algorithm is not parallelized. Radixsort (`-A radix`) however is fully parallelized but is not recommended for repetitive data.

In terms of space consumption Skew7 uses large amounts of secondary memory in your TMP directory, Radixsort uses large amounts of main memory. As long as you have enough secondary memory (approx. 20 times the size of the input fasta), we recommend using Skew.

#### Which alphabets are allowed?

GenMap can only handle nucleotide sequences (A, C, G, T/U, N). If you load files including other letters (such as IUPAC notation for ambiguous bases), GenMap will print a warning and convert them to N.

#### How to load raw files (.map, .freq8, .freq16) in C++?

If you want to load the raw output with the frequency or mappability vector into your program, you can use the following snippet:

```cpp
#include <vector>
#include <fstream>
#include <iostream>
#include <iterator>

template <typename value_t>
void load(std::vector<value_t> & vec, std::string && path)
{
    std::ifstream file(path, std::ios::binary);
    if (!file.eof() && !file.fail())
    {
        file.seekg(0, std::ios_base::end);
        std::streampos fileSize = file.tellg();
        vec.resize(fileSize / sizeof(value_t));
        file.seekg(0, std::ios_base::beg);
        file.read(reinterpret_cast<char*>(&vec[0]), fileSize);
        file.close();
        return;
    }
    // something went wrong ...
}

int main(int argc, char ** argv)
{
    // Example: load the mappability vector
    std::vector<float> mappability;
    load(mappability, "c.map");
    // print mappability vector
    std::copy(mappability.begin(), mappability.end(), std::ostream_iterator<float>(std::cout, " "));
    std::cout << '\n';

    // Example: load the frequency vector (for freq16 files please use uint16_t)
    std::vector<uint8_t> frequency;
    load(frequency, "c.freq8");
    // print frequency vector
    std::copy(frequency.begin(), frequency.end(), std::ostream_iterator<int>(std::cout, " "));
    std::cout << '\n';

    return 0;
}
```

#### How to compute the mappability on multiple fasta files or genomes?

GenMap can compute the mappability of more than one genome or fasta file. The index can be constructed on multiple files by passing the directory (`genmap index -FD /path/to/directory/with/fasta/files -I /multi/fasta/index/output`). It will index all fa/fasta/fastq files in the directory, but it will not traverse the directory recursively, i.e., fasta files in sub-directories will not be considered.

The mappability is computed just like on a single fasta file by passing the index (`genmap map -I /multi/fasta/index/output ...`). It will count for each k-mer in every fasta file how often it occurs in all indexed fasta files. Mappability files are written to the output directory for each indexed fasta file separately.

There is an additional feature to only count an occurrence of a k-mer only once per fasta file. By passing `--exclude-pseudo` the mappability algorithm will only count the number of indexed fasta files / genomes that contain the k-mer at least once, i.e., if a k-mer occurs (with errors) multiple times in a single fasta file, it is only counted once.