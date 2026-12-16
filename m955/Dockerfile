# M-955 drill image: official Jellyfin 12.4 (same digest as production) + this plugin + postgresql-client-18.
# The plugin is staged under /opt/m955/plugin; an initContainer copies it into /config/plugins/PostgreSQL.
# No entrypoint change and no credentials in files: the provider reads POSTGRES_* from the environment.
ARG JELLYFIN_IMAGE=jellyfin/jellyfin:12.4@sha256:fea863d0cd9ec445985d9c75fc6ed64e38a1d2766cf0c250a33d553f4fc1b771

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY .editorconfig Jellyfin.Plugin.Pgsql.sln build.yaml ./
COPY Jellyfin.Plugin.Pgsql/ ./Jellyfin.Plugin.Pgsql/
RUN dotnet restore Jellyfin.Plugin.Pgsql.sln \
 && dotnet publish Jellyfin.Plugin.Pgsql.sln -c Release --no-restore -o /app/publish

FROM ${JELLYFIN_IMAGE}
RUN set -eux; \
    . /etc/os-release; \
    apt-get update; \
    apt-get install -y --no-install-recommends ca-certificates curl gnupg; \
    curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor -o /usr/share/keyrings/pgdg.gpg; \
    echo "deb [signed-by=/usr/share/keyrings/pgdg.gpg] http://apt.postgresql.org/pub/repos/apt ${VERSION_CODENAME}-pgdg main" > /etc/apt/sources.list.d/pgdg.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends postgresql-client-18 pgloader sqlite3; \
    rm -rf /var/lib/apt/lists/*
COPY --from=build /app/publish/ /opt/m955/plugin/
COPY m955/database.xml /opt/m955/database.xml
RUN set -eux; pg_dump --version; psql --version; pgloader --version; sqlite3 --version; test -f /opt/m955/plugin/Jellyfin.Plugin.Pgsql.dll; ls -l /opt/m955/plugin
