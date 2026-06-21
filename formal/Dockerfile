# =============================================================================
# Reproducible environment for the PCP Tamarin model.
#
# Bundles tamarin-prover 1.12 + Maude so a reviewer can verify the proofs
# without installing anything locally.
#
#   docker build -t pcp-tamarin .
#   docker run --rm pcp-tamarin                 # re-prove the 14 security lemmas
#   docker run --rm pcp-tamarin make all        # + the 2 executability witnesses
#   docker run --rm pcp-tamarin make check      # re-check the embedded proofs
#   docker run --rm -it pcp-tamarin bash        # interactive shell
#
# If the default download URL ever breaks, find the right asset on
# https://github.com/tamarin-prover/tamarin-prover/releases and override it:
#   docker build --build-arg TAMARIN_URL=<url> -t pcp-tamarin .
# =============================================================================
FROM ubuntu:24.04

ARG TAMARIN_VERSION=1.12.0
ARG TAMARIN_URL=https://github.com/tamarin-prover/tamarin-prover/releases/download/${TAMARIN_VERSION}/tamarin-prover-${TAMARIN_VERSION}-linux64-ubuntu.tar.gz

# A UTF-8 locale is REQUIRED: Tamarin pretty-prints proofs containing Unicode
# quantifiers (forall/exists). Under the default C/POSIX locale it aborts with
# "commitBuffer: invalid argument (cannot encode character '\8704')". C.UTF-8 is
# built into glibc on Ubuntu 24.04, so no locale package or locale-gen is needed.
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# Maude is the rewriting engine Tamarin drives; graphviz renders the GUI/proof
# graphs; make runs the convenience targets; curl/ca-certificates fetch Tamarin.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
        maude graphviz make curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

# Tamarin prover: download the prebuilt 1.12 Linux binary onto PATH.
RUN curl -fsSL "${TAMARIN_URL}" -o /tmp/tamarin.tar.gz \
 && tar -xzf /tmp/tamarin.tar.gz -C /tmp \
 && find /tmp -type f -name tamarin-prover -exec install -m 0755 {} /usr/local/bin/tamarin-prover \; \
 && rm -rf /tmp/tamarin.tar.gz \
 && tamarin-prover --version

WORKDIR /formal
COPY pcp.spthy pcp_proved.spthy Makefile README.md ./

# Default: re-prove the 14 security lemmas from scratch (~10 s). Override the
# command to run any Makefile target, e.g.  docker run --rm pcp-tamarin make all
CMD ["make", "security"]
