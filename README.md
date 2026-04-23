*This project has been created as part of the 42 curriculum by dael-ter.*

# get_next_line

## Description

The **get_next_line** project consists of implementing a function in C that reads a file descriptor **line by line**.  
The goal of this project is to understand low-level file handling, memory management, and the use of static variables to preserve data between function calls.

The function `get_next_line()` returns one line at a time from a given file descriptor, including the newline character (`\n`) if present, until the end of the file is reached.


## Instructions

### Compilation
To compile the project, simply run:
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c

```

### Execution
To test the project, a simple `main.c` file can be used:
```c 
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>
int main()
{
	int fd = open("test.txt", O_RDONLY);
	char *line = get_next_line(fd);
	printf("%i", fd);
	while(line)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	free(line);
}
```

## Resources

### Peer Support
I received valuable help from my peers during the project. They provided feedback, explained tricky parts of the algorithm, and helped me debug issues. Their collaboration was an important resource in completing this work.

### Official Documentation
- **42 Subject PDF** — the official project description provided by 42.

### Use of AI AI was used for:
- Drafting and formatting this README file.
- Clarifying algorithm explanation and justification.
- Suggesting resource references and improving readability.
- Understanding key concepts of the project.


## Algorithm Explanation & Justification

The algorithm for **get_next_line** is based on buffered reading with persistent state:

1. **Buffer Reading**  
   Data is read from the file descriptor in chunks of size `BUFFER_SIZE`.  
   This reduces the number of system calls (`read`) and improves efficiency.

2. **Static Storage**  
   A static variable stores leftover data between function calls.  
   This ensures continuity when reading across multiple calls without losing partial lines.

3. **Line Extraction**  
   Each call searches for a newline character (`\n`).  
   If found, the line up to and including the newline is returned, and the remainder is stored for the next call.  
   If not found, the function continues reading until either a newline or EOF is reached.

4. **Memory Management**  
   Dynamic allocation ensures each returned line is independent.  
   Helper functions handle string concatenation, substring extraction, and freeing memory to avoid leaks.

**Justification:**  
This approach balances efficiency and simplicity. Using a static buffer avoids re‑reading data unnecessarily, while dynamic allocation ensures flexibility for variable‑length lines. The algorithm is robust for different file sizes and works seamlessly with multiple file descriptors if implemented with an array of static buffers indexed by `fd`.
