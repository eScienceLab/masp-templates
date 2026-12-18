# About this repository
This repository is a fork of [masp-templates](https://github.com/Language-Research-Technology/masp-templates), and is intended for experimenting with the use of MASP to represent the rules defined in the [Five Safes v1.0 profile](https://github.com/eScienceLab/Five-Safes-RO-Crate).

The original repository has been extended as follows:

* The `profiles` folder was copied from [ro-crate-masp-examples](https://github.com/Language-Research-Technology/ro-crate-masp-examples). It provides examples of profiles expressed using MASP, and a location for developing the Five Safes v1.0 MASP profile.

* The `ro-crate-masp-validator` and `ro-crate-masp-tools` packages were added as dependencies to enable validation and profile documentation generation.

* The `data` folder was added to store example RO-Crate metadata files to be validated against the profiles defined in `profiles`.

## Setting up the environment

### Prerequisites
- Node.js (version 20 or later)
- npm
- Git

### Installation
Clone the repository:
```bash
git clone https://github.com/eScienceLab/masp-templates.git
cd masp-templates
```

Install the required dependencies:
```bash
npm install
```

This installs the MASP validator and documentation generation tools, along with their dependencies.

## Running validation

To validate an RO-Crate metadata file against a MASP profile, run:
```bash
npx masp-validate <target-crate.json> <profile-crate.json>
```

where:
- `target-crate.json` is the RO-Crate metadata file to validate, typically located in the `data` folder.
- `profile-crate.json`is the MASP profile metadata file, located in the corresponding subfolder of `profiles`.
To obtain the validation results in JSON format, add the `--json` option.