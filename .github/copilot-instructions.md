---
description: Workspace instructions for the SocOps Blazor bingo game project. Provides guidance on Blazor development, custom CSS utilities, and frontend design practices.
---

# Mandatory Development Checklist
- [ ] **Init**: Ensure .NET 10+ SDK installed and project dependencies restored
- [ ] **Build**: Run `dotnet build SocOps/SocOps.csproj` successfully
- [ ] **Test**: Verify app runs with `dotnet run --project SocOps/SocOps.csproj` and functions correctly

# SocOps Blazor Project
Blazor WebAssembly social bingo game for mixers.

## Guidelines
- **Architecture**: Components in `SocOps/Components/`, Pages in `Pages/`, Services in `Services/`, Models in `Models/`, Data in `Data/`.
- **Styling**: Use utilities in `wwwroot/css/app.css`; see `.github/instructions/css-utilities.instructions.md`.
- **Design**: Follow `.github/instructions/frontend-design.instructions.md` for creative, distinctive UI.
- **Build/Run**: `dotnet build SocOps/SocOps.csproj` / `dotnet run --project SocOps/SocOps.csproj`.
- **Conventions**: C# 10+, PascalCase components, modular design.

## Key Files
- `Program.cs`, `App.razor`, `_Imports.razor`, `MainLayout.razor`.
- Game logic: `BingoGameService`, `BingoLogicService`, `Questions.cs`, `GameState.cs`.

Maintain game functionality and UX.
