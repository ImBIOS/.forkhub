# ImBIOS public ForkHub catalog

This catalog records how to check an upstream change and decide whether a local workaround is still needed. [ForkHub](https://github.com/with-fh/forkhub) can import the intent and its acceptance criteria.

## Intel AX201 on Ubuntu

An Intel AX201 on a Lenovo 82FX connected at 20 MHz to an indoor access point advertising 80 MHz in Indonesia. The first question after a kernel update is whether the original Ubuntu driver can now negotiate the wider channel on its own.

- [Read the intent](repos/git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute/patches/ax201-stock-width-82fx/INTENT.md) for the Ubuntu source paths to review.
- [Check the acceptance criteria](repos/git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute/patches/ax201-stock-width-82fx/ACCEPTANCE.md) for the real-radio test and the separate Secure Boot rehearsal.
- [Run the read-only diagnostic](https://github.com/ImBIOS/ax201-indonesia#check-your-laptop) for English and Indonesian instructions and measurements.

From a configured ForkHub workspace, run the following command in the upstream checkout to import the review documents.

```sh
fh import 'https://github.com/ImBIOS/.forkhub/blob/main/repos/git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute/patches/ax201-stock-width-82fx/INTENT.md'
```

The public entry is a manual review checklist. It contains no kernel patch, firmware dump, signing credentials, local deployment policy or installer. Importing it makes no changes to the running driver.
