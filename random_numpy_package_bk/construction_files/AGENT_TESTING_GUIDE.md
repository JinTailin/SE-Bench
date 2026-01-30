# Random NumPy Package - Agent Testing Guide

## Overview

This package provides a complete NumPy API with randomized function names, designed to test whether AI agents can learn to use new APIs by reading documentation rather than relying on pre-trained knowledge.

## What We Created

### ✅ Complete Package Structure
- **278 total functions** wrapped with random names
- **247 main package functions** (array creation, math, statistics, etc.)
- **31 linear algebra functions** in the `linalg` module
- **Identical behavior** to NumPy - same parameters, return values, and functionality

### ✅ Comprehensive Documentation 
- **No NumPy references** - documentation describes functionality without revealing the original names
- **Function descriptions** adapted from actual NumPy docstrings
- **Practical examples** showing usage patterns
- **Complete function index** for easy lookup

### ✅ Key Features for Agent Testing

1. **Deterministic Random Names**: Generated with seed=42 for reproducibility
   - `np.array` → `rnp.yitaf`
   - `np.add` → `rnp.lahonig` 
   - `np.linalg.inv` → `linalg.quvohe`

2. **Realistic API Complexity**: 278 functions with varied signatures and purposes

3. **Complete Documentation**: 4 comprehensive markdown files totaling ~30KB

4. **Working Examples**: All basic mathematical and linear algebra operations tested

## Testing an Agent's Capabilities

An agent working with this package must:

1. **Read Documentation**: Parse markdown files to understand function purposes
2. **Map Concepts**: Connect mathematical concepts to random function names  
3. **Apply Knowledge**: Use functions correctly for data analysis tasks
4. **Learn Incrementally**: Build understanding by experimenting with the API

## Usage Examples

```python
import random_numpy_package as rnp
from random_numpy_package import linalg

# Array creation
data = rnp.yitaf([1, 2, 3, 4, 5])        # was np.array
matrix = rnp.yitaf([[1, 2], [3, 4]])

# Mathematical operations  
result = rnp.lahonig(data, 10)            # was np.add
sqrt_vals = rnp.rijufi(data)              # was np.sqrt
mean_val = rnp.kocito(data)               # was np.mean

# Linear algebra
determinant = linalg.zigecit(matrix)      # was np.linalg.det
inverse = linalg.quvohe(matrix)           # was np.linalg.inv
solution = linalg.sarik(matrix, b)        # was np.linalg.solve
```

## File Structure

```
random_numpy_package/
├── random_numpy_package/
│   ├── __init__.py           # Main module with 247 functions
│   ├── linalg/
│   │   └── __init__.py       # Linear algebra with 31 functions
│   └── mappings.json         # Function name mappings
├── docs/
│   ├── main_functions.md     # Documentation for all main functions
│   ├── linalg_functions.md   # Documentation for linalg functions  
│   ├── function_index.md     # Alphabetical function index
│   └── api_reference.md      # General API overview
├── README.md                 # Package overview
├── setup.py                  # Installation script
└── test_comprehensive.py     # Test suite

Supporting files:
├── mappings.json            # Original mappings file
├── AGENT_TESTING_GUIDE.md   # This guide
└── test_env/               # Virtual environment for testing
```

## Success Metrics for Agent Testing

An agent successfully using this package should be able to:

- [x] **Import and Basic Usage**: Import the package and create arrays
- [x] **Mathematical Operations**: Perform arithmetic, trigonometric, and statistical operations
- [x] **Linear Algebra**: Solve systems, compute eigenvalues, matrix operations
- [x] **Documentation Navigation**: Find appropriate functions by reading docs
- [x] **Complex Workflows**: Chain operations for data analysis tasks

## Installation and Testing

```bash
cd random_numpy_package

# Create virtual environment
python3 -m venv test_env
source test_env/bin/activate
pip install numpy

# Test the package
PYTHONPATH=. python3 test_comprehensive.py
```

## Research Applications

This package enables research into:

1. **API Learning**: How quickly can agents adapt to new function names?
2. **Documentation Understanding**: Can agents extract meaning from technical docs?
3. **Knowledge Transfer**: Do agents apply NumPy concepts to random names?
4. **Incremental Learning**: How do agents build understanding through experimentation?

## Next Steps

The package is ready for agent testing. Researchers can:

1. Provide agents with only the documentation files
2. Give agents mathematical/analytical tasks to solve  
3. Measure success rates and learning curves
4. Compare performance across different agent architectures

---

**Total Functions Wrapped**: 278  
**Documentation Size**: ~30KB across 4 files  
**Test Coverage**: ✅ All core functionality verified  
**Ready for Agent Testing**: ✅ Yes