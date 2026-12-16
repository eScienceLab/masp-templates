# About this repository
This repository is a fork of [masp-templates](https://github.com/Language-Research-Technology/masp-templates).

This fork is intended to allow experimentation with using MASP to implement (at least some of) the rules specified in the [Five Safes v1.0 profile](https://github.com/eScienceLab/Five-Safes-RO-Crate).

The `profiles` folder from [ro-crate-masp-examples](https://github.com/Language-Research-Technology/ro-crate-masp-examples) was copied into this fork. This provides examples of profiles expressed using MASP, as well as a location for the Five Safes v1.0 MASP profile to be created.

The `ro-crate-masp-validator` and `ro-crate-masp-tools` packages were added as dependencies. This allows developers to validate RO-Crate metadata files against MASP profiles and generate profile documentation, following the setup of `ro-crate-masp-examples`. This will be particularly useful when experimenting with the Five Safes v1.0 profile.

Finally, the `data` folder was added to provide a location for example RO-Crate metadata files that can be validated against the Five Safes v1.0 MASP profile (or any other profile defined in `profiles` through a MASP json schema).
