############################
# Stage 1: Runtime
############################
FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS iperf

############################
# Metadata
############################
LABEL maintainer="Daniel Wydler" \
      org.opencontainers.image.authors="Daniel Wydler" \
      org.opencontainers.image.description="A user-friendly PHP Looking Glass - Reloaded" \
      org.opencontainers.image.documentation="https://github.com/wydler/LookingGlass-Docker/blob/master/README.md" \
      org.opencontainers.image.source="https://github.com/wydler/LookingGlass-Docker" \
      org.opencontainers.image.title="lookingglass-iperf" \
      org.opencontainers.image.url="https://hub.docker.com/r/wydler/lookingglass-iperf"

#############################################
# Runtime dependencies
#############################################
RUN apk add --no-cache \
      iperf3 \
      procps-ng

############################
# Security hardening
# - create non-root user
# - no home directory
# - no login shell
############################
RUN adduser -D -H -s /sbin/nologin -u 10001 iperf

############################
# Switch to non-root user
############################
USER 10001
    
############################
# iperf3 default port
# TCP + UDP server port
############################
EXPOSE 5201/tcp 5201/udp

############################
# Entrypoint
# Allows: docker run image <args>
# Keeps image flexible
############################
ENTRYPOINT ["iperf3"]

############################
# Healthcheck
# IMPORTANT:
# We avoid network loopback tests (unreliable in containers)
# Instead we check if process is running
############################
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD ["pgrep", "iperf3"]

# iperf3 -s = run in Server mode
CMD ["-s"]
