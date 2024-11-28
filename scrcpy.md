**scrcpy** is a versatile utility application to record the display of Android devices like the REV Robotics Controller Hub. While it very useful in preparing documentation for end-users, it can be of assistance too in communicating screenshots for troubleshooting with remote support teams.

**DO NOT USE** Ubuntu or other Linux repositories for the installation. You should always insist on using the files at the corresponding [GitHub site](https://github.com/Genymotion-device/scrcpy) for the installation in your environment.

The author clearly states:
The [GitHub repo](https://github.com/Genymotion-device/scrcpy) is the only official source for the project. Do not download releases from random websites, even if their name contains scrcpy.

As an example of once bitten twice shy:
I used `sudo apt install scrcpy` under Ubuntu 24.10 and received version 1.5!!! I needed help and posted an issue at the official scrcpy GitHub site. The author was kind enough to identify my basic mistake -- _obsolete_ version. As soon as I installed the current version, my issue disappeared.
