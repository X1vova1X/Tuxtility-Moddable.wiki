## **Page 1: Introduction & Concepts**

### What is Tuxtility Moddable?

**Tuxtility Moddable** is a developer-oriented extension base for creating custom Scratch/TurboWarp blocks in JavaScript.  
It’s intended for *flavor development* and **is not for regular end-user projects**.  
This extension allows you to define new blocks and their behavior directly in code, with extra tools for handling permissions and advanced features.

### Key Concepts

- **Blocks:** The basic units you create—commands, reporters, booleans, etc.—each as an object in the `blocks` array.
- **Arguments:** Inputs to blocks (text, numbers, booleans, dropdowns).
- **TPM (Tuxtility Permission Manager):** A helper for requesting user permission before running risky code (e.g., JS execution, geolocation).
- **registerBlock / registerArgument:** Utility functions to standardize block and input definitions.