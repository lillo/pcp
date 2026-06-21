# =============================================================================
# Makefile --- Tamarin verification of the PCP model (formal/pcp.spthy)
#
# Requirements: tamarin-prover 1.12 and a supported maude on $PATH.
#
# The model has two compilation modes (see the EXEC block at the end of
# pcp.spthy):
#   * default (no flag)  --- the 14 security lemmas, proved in the full model;
#   * -D=EXEC            --- adds one restriction (exec_one_accept) plus two
#                            exists-trace non-vacuity witnesses. The restriction
#                            is a bounding device and MUST NOT be active for the
#                            security lemmas, hence the compile-time guard.
#
# The derivation precheck times out benignly on this theory; --derivcheck-timeout=0
# disables it (it is independent of proof search).
#
# Quick start:
#   make security        # prove the 14 security lemmas (~10 s)
#   make executability   # prove the 2 witnesses        (~30 s)
#   make check           # validate the embedded proofs in pcp_proved.spthy
# =============================================================================

THY     := pcp.spthy
PROVED  := pcp_proved.spthy
TAMARIN := tamarin-prover
DERIV   := --derivcheck-timeout=0

.PHONY: all security executability proofs check interactive clean help
.DEFAULT_GOAL := help

help:
	@echo "PCP Tamarin model --- targets:"
	@echo "  make security        prove the 14 security lemmas (full model, no flag)"
	@echo "  make executability   prove the 2 exists-trace witnesses (-D=EXEC)"
	@echo "  make all             security + executability"
	@echo "  make proofs          (re)generate $(PROVED) with proofs embedded"
	@echo "  make check           re-check the embedded proofs in $(PROVED) (no fresh search)"
	@echo "  make interactive     open pcp.spthy in the Tamarin GUI"
	@echo "  make clean           remove $(PROVED)"

# --- proof search from scratch -------------------------------------------------

# 14 security lemmas, full (unbounded) model. EXEC content is invisible here.
security:
	$(TAMARIN) $(DERIV) --prove $(THY)

# 2 non-vacuity witnesses, bounded executability scenario. --auto-sources is
# required for convergence (32 steps each); the bound (exec_one_accept) cuts the
# SubState self-loop regress. Do NOT add bare --prove here: under -D=EXEC that
# would also run the 14 security lemmas under the bound, which is meaningless.
executability:
	$(TAMARIN) -D=EXEC --auto-sources -c=20 $(DERIV) \
	    --prove=sanity_honest_accept --prove=selective_rejection $(THY)

all: security executability

# --- proof-embedded artifact (check-only) -------------------------------------

# Generate the security proofs and embed them into $(PROVED).
proofs: $(PROVED)
$(PROVED): $(THY)
	$(TAMARIN) $(DERIV) --prove --output=$(PROVED) $(THY)

# Re-check the embedded proofs: Tamarin validates the stored proof steps and
# reports the 14 lemmas as "verified" without searching the space afresh.
check: $(PROVED)
	$(TAMARIN) $(DERIV) $(PROVED)

# --- misc ---------------------------------------------------------------------

interactive:
	$(TAMARIN) $(DERIV) interactive $(THY)

clean:
	rm -f $(PROVED)
