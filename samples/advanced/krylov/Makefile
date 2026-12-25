TOP=../../..
include $(TOP)/Make.inc

SRC=Xlyapunov_sample.P90 Xlyapunov_block_sample.P90
FSRC=$(patsubst %.P90,%.F90,$(subst X,amg_$(ARITH),$(SRC)))

.PHONY: src ssingle sdouble scomplex sdcompl bsrc cpy clean
src: ssingle sdouble scomplex sdcompl
ssingle:
	$(MAKE) bsrc ARITH=s
sdouble:
	$(MAKE) bsrc ARITH=d
scomplex:
	$(MAKE) bsrc ARITH=c
sdcompl:
	$(MAKE) bsrc ARITH=z

bsrc: $(FSRC)

$(FSRC): amg_$(ARITH)%.F90: X%.P90 $(TOP)/$(ARITH).sed
	sed -f $(TOP)/$(ARITH).sed $< >$@

cpy: src
	$(TOP)/cpy.sh $(TOP) $(TARGET)/samples/advanced/krylov *.F90

clean:
	$(RM) *.F90 *.o
