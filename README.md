# Bidder verification (Windows .NET, C#)

Checks registered bidders before they can place a bid. This repo is the Windows .NET version (C#).

Each bidder verifies once at registration; the paddle only goes live after a pass.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

Keep the engine files next to the built executable, or the service can't find them.

## See also

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Lift whatever's useful here into your own project.
