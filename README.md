# OpenBench

OpenBench is an open-source Chess Engine Testing Framework for UCI engines. OpenBench provides a lightweight interface and client to facilitate running fixed-game tests as well as SPRT tests to benchmark changes to engines for performance and stability. OpenBench supports [Fischer Random Chess](https://en.wikipedia.org/wiki/Chess960).

OpenBench is the primary testing framework used for the development of [Ethereal.](https://github.com/AndyGrant/Ethereal) The primary instance of OpenBench can be found at [http://chess.grantnet.us](http://chess.grantnet.us/). The Primary instance of OpenBench supports development for
[Berserk](https://github.com/jhonnold/berserk), [Bit-Genie](https://github.com/Aryan1508/Bit-Genie), [BlackMarlin](https://github.com/dsekercioglu/blackmarlin), [Demolito](https://github.com/lucasart/Demolito), [Drofa](https://github.com/justNo4b/Drofa), [Ethereal](https://github.com/AndyGrant/Ethereal), [FabChess](https://github.com/fabianvdW/FabChess), [Halogen](https://github.com/KierenP/Halogen), [Igel](https://github.com/vshcherbyna/igel), [Koivisto](https://github.com/Luecx/Koivisto), [Laser](https://github.com/jeffreyan11/laser-chess-engine), [RubiChess](https://github.com/Matthies/RubiChess), [Seer](https://github.com/connormcmonigle/seer-nnue), [Stash](https://github.com/mhouppin/stash-bot), [Weiss](https://github.com/TerjeKir/weiss), [Winter](https://github.com/rosenthj/Winter), and [Zahak](https://github.com/amanjpro/zahak). A dozen or more engines are using their own private, local instances of OpenBench.

You can join OpenBench's [Discord server](https://discord.com/invite/9MVg7fBTpM) to join the discussion, see what developers are working on and talking about, or to find out how you can contribute to the project and become a part of it. OpenBench is heavily inspired by [Fishtest](https://github.com/glinscott/fishtest). The project is powered by the [Django Web Framework](https://www.djangoproject.com/) and [fastchess](https://github.com/Disservin/fastchess).

Documentation for OpenBench is available in the [Wiki](https://github.com/AndyGrant/OpenBench/wiki)

## Running a Worker on Another Machine

No `.env` file is needed. Build the upstream worker image once, then run it directly:
```bash
docker build -t openbench-client ./Docker
docker run -d --name openbench_worker --restart unless-stopped -e OPENBENCH_USERNAME=<WORKER_USER> -e OPENBENCH_PASSWORD=<WORKER_PASSWORD> -e OPENBENCH_SERVER=http://192.168.1.2:8080 -e OPENBENCH_IDENTITY=<MACHINE_NAME> -e OPENBENCH_THREADS=8 openbench-client
```

*(Optionally add `-v openbench_worker_client:/home/worker/OpenBench/Client` to cache compiled engines, books, and `fastchess-ob` across restarts.)*

On **Linux**, you can also use upstream's pinned multi-worker helper in `Docker/` (`make plan` / `make spawn`; see `Docker/README.md`).

If you already have a `.env` file configured, you can also run via Compose:
```bash
docker compose run --no-deps -d -e OPENBENCH_SERVER=http://192.168.1.2:8080 -e OPENBENCH_USERNAME=<WORKER_USER> -e OPENBENCH_PASSWORD=<WORKER_PASSWORD> -e OPENBENCH_IDENTITY=<MACHINE_NAME> -e OPENBENCH_THREADS=8 worker
```

## Running on Homelab

```bash
cp .env.example .env
```
Edit values and then 
```bash
docker compose up -d
```
