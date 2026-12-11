# Windows .NET example: shift start check

Here is a Windows .NET project in C# that handles this case. Makes sure the right worker starts a shift on a shared device.

Worker captures at the tablet, match runs against the roster photo, and the shift starts.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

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

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

I tested this on a couple of devices only. Your results may differ.
