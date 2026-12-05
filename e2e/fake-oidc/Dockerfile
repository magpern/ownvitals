# syntax=docker/dockerfile:1.27.1@sha256:4edf897a3ffa55b89f906fc8cc78afdb3f1834cc9c7083565e611a8a7d5fe99e
# The e2e stack's stand-in for Google's token and JWKS hosts. Not part of the release image.
FROM node:24.23.0-bookworm-slim@sha256:f3690d9da7fcdea20facb2f14f08cbd0f6e442164d8b4bae44f11e850597b48f

WORKDIR /app
COPY --chown=root:root server.mjs ./
USER node
EXPOSE 443 9100
CMD ["node", "server.mjs"]
