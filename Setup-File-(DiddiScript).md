# DiddiScript setup files

These files \(commonly named `ramz.diddi`\) are files created to label a project as a _Ramz Editions_ project or product, if it is not allocated on the specified folder for Ramz Editions (Example: `C:/Program Files/Ramz Editions`on Windows) 

For example, if you have a project named "DocumentMaker" hosted on "C:/Program Files/DocumentMaker", you must create a `ramz.diddi` like this:

```
/*
   "ramz.diddi": Setup file for Ramz Editions products

   This file is added when a Ramz Editions project is not based on the folder
   "C:/Program Files/Ramz Editions". This tell the Diddi's machines that the
   product it is a real Ramz Editions creation.
*/

RamzProductName = "DocumentMaker";                   !# Product name
RamzProductDir = "C:/Program Files/DocumentMaker";   !# Product direction
```

## The difference with common DiddiScript files

DiddiScript setup files are special because:

- They must be on a special folder named `.ramz/` on the project folder.
  - In the case of the "DocumentMaker", `ramz.diddi` must be on **`C:/Program Files/DocumentMaker/.ramz/ramz.diddi`**
- By now, setup files are the only DiddiScript files with variable definition allowed.
  - These variables are, for example, `RamzProductName` and `RamzProductDir`.
  - **NOTE:** This availability may be for all DiddiScript files in the future.