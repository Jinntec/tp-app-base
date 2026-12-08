# tp-app-base

Base image for Tei_Publisher generated apps, without autodeployed stock apps, but centraly configurable tei-publisher dependencies.

Automatic builds run daily on CI. Images are published to GitHubs container Registry. To pull:

```shell
docker pull ghcr.io/jinntec/base:tp11-e6.4.1
```

## Tagging Scheme

Kommodo pins a TEI Publisher generation and the resolved eXist version:

- `ghcr.io/jinntec/base:tp9-e6.4.1` with floating tag `tp9`
- `ghcr.io/jinntec/base:tp10-e6.4.1` and `ghcr.io/jinntec/base:tp11-e6.4.1`, with floating tags `tp10` and `tp11`

TP 10 and 11 are the same image: `tei-publisher-lib` 6.1.2 and roaster 1.13.1. TP 9 is a separate build with `tei-publisher-lib` 4.0.4 and the same roaster. Templating is 1.2.1 on both.

`org.opencontainers.image.version` is the eXist version. `dev.jinntec.tp.generation` is `9` or `10,11`.

CI tests eXist `6.2.0`, `6.4.0`, `release`, and `latest` with the Dockerfile defaults, and both edition builds on eXist `6.4.1`. `release` and `latest` are moving tags, not edition pins.

## Configuration Changes

The images modify exist to enhance security and performance for production uses. Namely:

- The [security recommendations](https://www.exist-db.org/exist/apps/doc/production_good_practice.xml#sect-attack-surface) for reducing potential attack surface.
- Building on [distroless nonroot](https://github.com/GoogleContainerTools/distroless) exist user is set accordingly.
- Performance tweaks to locktables
- Performance tweaks to disable restxq

Further desirable settings can be found among the official [ansible roles](https://github.com/eXist-db/existdb-ansible-role).

## Disabled out of the box

The image build rewrites `conf.xml` and `web.xml` before the server starts.

- XQuery submission over REST requires an authenticated user. XUpdate submission is disabled, and direct REST access is hidden.
- XML-RPC rejects the guest user, including requests that send no credentials.
- RESTXQ, its servlet, and its startup trigger are removed.
- Java binding is off. External entities are off, and the entity resolver is disabled.
- The JNDI, mail, and SQL extension modules are set to `enabled="no"`.
- The lock table is disabled.

`file`, `process`, and `http-client` stay enabled. TEI Publisher uses `file` and `process` for LaTeX export, and `http-client` for IIIF and NLP.

## Expath dependencies

See the [Dockerfile](https://github.com/Jinntec/tp-app-base/blob/main/Dockerfile#L26) for the list of included dependencies.

## Running

Publish ports on loopback when the container runs directly on a machine:

```shell
docker run -d --name exist -p 127.0.0.1:8080:8080 -p 127.0.0.1:8443:8443 ghcr.io/jinntec/base:tp11-e6.4.1
```

Do not set `jetty.host=127.0.0.1` in the image. Jetty must listen on the container address so published ports and a reverse proxy on the Docker network can reach it. For production, leave `8080` unpublished on the host and let the proxy forward only the application paths.

## Use Case
