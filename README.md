# docker-postgis-builder

Build amd64 and arm64 images of PostGIS from upstream Dockerfile(s)

Currently only builds 15-3.5 because that is what we use due to TAKServer limitations.

## Versioning note

The SemVer tag for our image uses the following convention

- Major is the PostgreSQL major version
- Minor is PostGIS major version
- Patch us PostGIS minor version
- Build is change date for _this repo_
