

# ApexAim Pro



A standalone Windows desktop aim-training application built with C#,

.NET 10 and WPF.



ApexAim Pro is designed to help users practise mouse accuracy and

consistency in a dedicated training environment, separate from live games.



## Project status



- Current target version: 0.1.0

- Development stage: Application foundation

- Release status: Not released

- Initial platform: Windows 11 desktop



The initial planned features are:



1. Static Target Trainer.

2. Session History.



These features are planned and have not yet been implemented.



## Technology



- C#

- .NET 10

- Windows Presentation Foundation (WPF)

- xUnit for automated testing

- Local JSON storage planned for session history



The application is designed to remain standalone and use built-in

.NET functionality wherever practical.



## Project structure



```text

ApexAimPro/

├── src/

│   ├── ApexAimPro.App/

│   │   └── WPF desktop application

│   └── ApexAimPro.Core/

│       └── Application logic

├── tests/

│   └── ApexAimPro.Tests/

│       └── Automated tests

├── ApexAimPro.slnx

├── AGENTS.md

├── BACKLOG.md

├── CHANGELOG.md

├── CONTRIBUTING.md

├── HANDOVER.md

└── README.md

```



## Development setup



Requirements:



- Windows 11

- .NET 10 SDK

- Windows PowerShell



Clone the repository and open the project directory in PowerShell.



### Build



```powershell

dotnet build .\ApexAimPro.slnx

```



### Run the desktop application



```powershell

dotnet run --project .\src\ApexAimPro.App\ApexAimPro.App.csproj

```



### Run automated tests



```powershell

dotnet test .\ApexAimPro.slnx

```



Automated tests will be added as application functionality is implemented.



## Design direction



The application uses a dark desktop interface with:



- Charcoal backgrounds.

- White and muted text.

- Orange accent colours.

- A simple sidebar navigation layout.



## Project rules



- Maximum of two small features per software version.

- Obtain explicit approval before implementing planned features.

- Keep additional ideas in `BACKLOG.md`.

- Do not commit, push, merge or release without explicit approval.

- Keep the Core project independent of WPF.

- Prefer small, maintainable changes and focused tests.



## Safety boundary



ApexAim Pro is a standalone training application.



It must never interact with live games or anti-cheat systems through

memory access, injection, overlays, automated input, or bypass techniques.



## Repository



https://github.com/Keanenffr-04/ApexAimPro

