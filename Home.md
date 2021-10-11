# Project Status
This wiki is a place where we can share change descriptions, release notes, and project roadmap in more detail. Many of the notes here can also be found in the project source [ReleaseNotes.txt](https://github.com/microsoft/VisualXpress/blob/main/ext/ReleaseNotes.txt)

## Version 2.10.2
Our Visual Studio 2022 Preview usage is growing, and it's time that VisualXpress extension build to support it. With this release the extension now supports 2017, 2019, 2022. There were no significant source code changes required to make this work.

* VisualXpress extension support for Visual Studio 2022

## Version 2.10.1
When working remotely, it's becoming more common for users to connect to perforce Broker servers over SSL, instead of relying on VPN to internal servers. This version fixes some long-standing issues with the tool using P4PORT values such as *ssl:perforce.contoso.com*. VisualXpress was also regretfully missing a decent UnitTest project.

* Fixing bug connecting to a Perforce server over SSL
* Updating to .NET Framework 4.7.2 for long path support by default
* Updating VSSDK packages to latest VS 2017
* Addition of VisualXpress.UnitTest project with a couple simple new tests
