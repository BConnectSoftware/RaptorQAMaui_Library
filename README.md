\# RaptorQA .NET MAUI SDK



RaptorQA is an in-app quality assurance reporting solution

for mobile application development and testing.



The RaptorQA .NET MAUI SDK enables developers and QA testers

to submit detailed quality assurance reports directly from

their iOS and Android applications.



\## Features



\- Native floating reporting button

\- Native iOS and Android reporting interfaces

\- Screenshot capture

\- Device and application information

\- Application and page-specific diagnostic information

\- Developer-defined report content

\- Pass/fail reporting and issue severity

\- Integration with RaptorQA reporting services

\- Microsoft Teams and Slack report delivery when configured



\## Supported Platforms



| Platform | Framework | Minimum OS |

|----------|-----------|------------|

| Android | .NET 11 MAUI | Android 7.0 (API 24) |

| iOS | .NET 11 MAUI | iOS 15.0 |



Applications must also meet the package's target framework

and MAUI dependency requirements.



iOS and Android can be configured independently.



\## Installation



The SDK is distributed as a NuGet package.



Package ID: `RaptorQA.SDK`



Version: `1.0.0`



Once published, install using the .NET CLI:



```bash

dotnet add package RaptorQA.SDK --version 1.0.0

```



\## SDK Integration



RaptorQA is initialized directly from the application's

native platform startup code.



\- Android: MainApplication

\- iOS: SceneDelegate



No additional application wrapper class is required.



Each configured platform requires its own registered

RaptorQA application key and account information.



For integration instructions, visit:



https://raptorqa.com/sdk



\## Application Distribution



RaptorQA is intended for application development,

quality assurance, and pre-production testing.



On Android, the reporting interface is disabled in

non-debuggable release applications.



On iOS, the reporting interface is available in supported

development and TestFlight environments and is designed

to be disabled in production App Store applications.



\## Documentation and Support



\- Website: https://raptorqa.com

\- SDK Documentation: https://raptorqa.com/sdk

\- Terms of Service: https://raptorqa.com/terms

\- Support: support@raptorqa.com



\## License



RaptorQA is proprietary software.



See \[LICENSE.txt](LICENSE.txt) for licensing information.



Copyright © 2026 BConnect Software LLC.

All rights reserved.

