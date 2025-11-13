# GET_NEXT_LINE - Quick Test Commands

## 🚀 Quick Start (5 minutes)

### Step 1: Setup Test Environment
```bash
# Create test files generator script
cat > generate_tests.sh << 'EOF'
#!/bin/bash
touch test_empty.txt
echo -n "Hello World" > test_single_no_nl.txt
echo "Hello World with newline" > test_single_nl.txt
cat > test_multiple.txt << EOL
First line
Second line
Third line
Fourth line
Fifth line
EOL
python3 -c "print('A' * 2500)" > test_long.txt
cat > test_empty_lines.txt << EOL


Line after two empty lines

Another line after empty line
EOL
echo -e "FD1 Line 1\nFD1 Line 2\nFD1 Line 3" > test_fd1.txt
echo -e "FD2 Line 1\nFD2 Line 2\nFD2 Line 3" > test_fd2.txt
echo -e "FD3 Line 1\nFD3 Line 2\nFD3 Line 3" > test_fd3.txt
echo "Test files created!"
EOF

chmod +x generate_tests.sh
./generate_tests.sh
```

### Step 2: Check Norminette
```bash
norminette *.c *.h
# Must see: "OK!" for all files
```

### Step 3: Test Compilation
```bash
# Copy the test suite (main.c) to your directory first
# Then compile with different BUFFER_SIZE values:

gcc -Wall -Wextra -Werror -D BUFFER_SIZE=1 -g3 \
    get_next_line.c get_next_line_utils.c main.c -o test_bs1

gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 -g3 \
    get_next_line.c get_next_line_utils.c main.c -o test_bs42

gcc -Wall -Wextra -Werror -D BUFFER_SIZE=10000 -g3 \
    get_next_line.c get_next_line_utils.c main.c -o test_bs10000
```

### Step 4: Run Tests
```bash
# Basic tests with BUFFER_SIZE=42
./test_bs42

# Extreme test with BUFFER_SIZE=1
./test_bs1

# Large buffer test
./test_bs10000

# Test with bonus (multiple FD)
./test_bs42 bonus

# Test stdin (manual)
./test_bs42 stdin
# Then type some lines and press Ctrl+D
```

### Step 5: Check for Memory Leaks
```bash
# Test with valgrind
valgrind --leak-check=full --show-leak-kinds=all \
    --track-origins=yes --verbose ./test_bs42

# Should show: "All heap blocks were freed -- no leaks are possible"
```

---

## 📋 Complete Test Checklist

### ✅ Pre-flight Checks
```bash
# 1. Norminette
norminette get_next_line.c get_next_line_utils.c get_next_line.h

# 2. File structure
ls -la
# Should see: get_next_line.c, get_next_line_utils.c, get_next_line.h
# Bonus: get_next_line_bonus.c, get_next_line_utils_bonus.c, get_next_line_bonus.h

# 3. Check for forbidden functions
grep -n "lseek" *.c
grep -n "global" *.c  # Should not use global variables
```

### 🔨 Compilation Matrix

| BUFFER_SIZE | Command | Expected |
|-------------|---------|----------|
| 1 | `gcc -Wall -Wextra -Werror -D BUFFER_SIZE=1 *.c` | ✅ Compiles |
| 8 | `gcc -Wall -Wextra -Werror -D BUFFER_SIZE=8 *.c` | ✅ Compiles |
| 42 | `gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 *.c` | ✅ Compiles |
| 1024 | `gcc -Wall -Wextra -Werror -D BUFFER_SIZE=1024 *.c` | ✅ Compiles |
| 9999999 | `gcc -Wall -Wextra -Werror -D BUFFER_SIZE=9999999 *.c` | ✅ Compiles |

### 🧪 Functional Tests

#### Test 1: Invalid FD
```c
// Expected: NULL, no crash, no leaks
get_next_line(-1);
get_next_line(42);  // If not opened
get_next_line(10000);
```

#### Test 2: Empty File
```bash
touch empty.txt
# Expected: get_next_line returns NULL
```

#### Test 3: Single Line No Newline
```bash
echo -n "Single line" > file.txt
# Expected: Returns "Single line" (no \n at end)
# Second call: NULL
```

#### Test 4: Single Line With Newline
```bash
echo "Single line" > file.txt
# Expected: Returns "Single line\n"
# Second call: NULL
```

#### Test 5: Multiple Lines
```bash
# Expected: Each call returns next line with \n
# Except last line (depends on file)
```

#### Test 6: Long Lines
```bash
python3 -c "print('A' * 10000)" > long.txt
# Expected: Entire line returned correctly
```

#### Test 7: Empty Lines
```bash
# File with just \n characters
# Expected: Returns "\n" for each empty line
```

#### Test 8: BUFFER_SIZE Edge Cases
```bash
# Line length = BUFFER_SIZE - 1: Works
# Line length = BUFFER_SIZE: Works
# Line length = BUFFER_SIZE + 1: Works
```

---

## 🎯 One-Liner Test Commands

### Quick Validation
```bash
# Norminette check
norminette *.c *.h | grep -v "OK" && echo "FAILED" || echo "PASSED"

# Compile check
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 *.c 2>&1 | grep error && echo "FAILED" || echo "PASSED"

# Memory leak check
valgrind --leak-check=full ./a.out 2>&1 | grep "no leaks are possible" && echo "PASSED" || echo "FAILED"
```

### Test All BUFFER_SIZE Values
```bash
for bs in 1 8 32 42 128 1024 9999; do
    echo "Testing BUFFER_SIZE=$bs"
    gcc -Wall -Wextra -Werror -D BUFFER_SIZE=$bs *.c -o test_$bs && \
    ./test_$bs && echo "✅ BS=$bs OK" || echo "❌ BS=$bs FAILED"
done
```

### Memory Leak Deep Check
```bash
valgrind --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --verbose \
         --log-file=valgrind-out.txt \
         ./test_bs42
cat valgrind-out.txt | grep "ERROR SUMMARY"
```

---

## 🏆 Bonus Tests

### Multiple File Descriptors
```c
int fd1 = open("file1.txt", O_RDONLY);
int fd2 = open("file2.txt", O_RDONLY);
int fd3 = open("file3.txt", O_RDONLY);

char *line1 = get_next_line(fd1);  // file1 line 1
char *line2 = get_next_line(fd2);  // file2 line 1
char *line3 = get_next_line(fd3);  // file3 line 1
char *line4 = get_next_line(fd1);  // file1 line 2
// Should maintain separate read positions!
```

### Single Static Variable Check
```bash
# Check the code
grep -n "static" get_next_line.c

# Should see only ONE static variable declaration
# Example: static char *buffer;
# OR: static char *buffers[OPEN_MAX];  (still counts as one)
```

---

## 🐛 Common Issues to Check

### 1. Memory Leaks
```bash
# Common leak points:
# - Not freeing buffer on error
# - Not freeing previous buffer when reallocating
# - Not freeing buffer when EOF reached
# - Not freeing joined strings

valgrind --leak-check=full ./a.out
```

### 2. Segmentation Faults
```bash
# Common causes:
# - Accessing freed memory
# - NULL pointer dereference
# - Buffer overflow

gdb ./a.out
# Then: run, bt (backtrace when crash)
```

### 3. Infinite Loops
```bash
# Set timeout
timeout 5s ./a.out || echo "TIMEOUT - Infinite loop?"
```

### 4. Wrong Output
```bash
# Compare with expected
./a.out > output.txt
diff output.txt expected.txt
```

---

## 📊 Evaluation Score Matrix

| Test Category | Points | Pass Criteria |
|--------------|--------|---------------|
| Norminette | GATE | All files OK! |
| Compilation | GATE | No errors/warnings |
| Error Handling | GATE | Returns NULL on errors |
| Empty file | 5 | Returns NULL |
| Single line (no \n) | 5 | Correct output |
| Single line (with \n) | 5 | Correct output |
| Multiple lines | 5 | All correct |
| BUFFER_SIZE=1 | 10 | Works perfectly |
| Large BUFFER_SIZE | 10 | Works perfectly |
| Edge cases BS | 10 | BS±1 works |
| Long lines | 10 | 2000+ chars OK |
| Short lines | 10 | 1-3 chars OK |
| Empty lines | 10 | \n handled |
| stdin | 10 | Reads from fd=0 |
| Multiple calls | 10 | Sequential OK |
| **BONUS: Multi FD** | 20 | Separate states |
| **BONUS: Single static** | 5 | Only 1 static var |

**Total: 100 points (125 with bonus)**

---

## 🚨 Automatic FAIL Conditions

1. ❌ Norminette errors
2. ❌ Compilation errors
3. ❌ Compilation warnings
4. ❌ Memory leaks (any amount)
5. ❌ Segmentation fault
6. ❌ Uses forbidden functions (lseek, global vars, etc.)
7. ❌ Doesn't handle errors (returns without checking malloc/read)

---

## 💡 Pro Tips for Evaluators

1. **Always test with BUFFER_SIZE=1 first** - It reveals most bugs
2. **Use valgrind on every test** - Memory leaks are auto-fail
3. **Test interleaved FD reads** - For bonus part
4. **Check edge cases** - Lines exactly BUFFER_SIZE length
5. **Test stdin manually** - Type various inputs
6. **Look at the code** - Understand the logic before testing
7. **Be thorough but fair** - Minor issues vs critical failures

---

## 📝 Quick Notes Section

Use this space for notes during evaluation:

**Student Name:** _______________

**Issues Found:**
- 
- 
- 

**Strengths:**
- 
- 
- 

**Final Grade:** _____ / 125