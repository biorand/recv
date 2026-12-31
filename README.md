# BioRand RECV

Resident Evil Code: Veronica randomizer (cloud-based).

## Dependencies

- biohazard-utils (submodule at `lib/biohazard-utils`)
- Ps2IsoTools (submodule at `lib/Ps2IsoTools`)

## Build

```bash
git submodule update --init --recursive
dotnet build
```

## Usage

```bash
# Local generation
dotnet run --project src/biorand-recv -- generate -i recvx.iso -o recvx_biorand.iso --seed 0

# Cloud agent mode, signing in as an app with the generator permission for the game
# (--client-id and --client-secret can be used instead of the environment variables)
export BIORAND_CLIENT_ID=<client id>
export BIORAND_CLIENT_SECRET=<client secret>
dotnet run --project src/biorand-recv -- agent https://api.example.com -i recvx.iso
```
