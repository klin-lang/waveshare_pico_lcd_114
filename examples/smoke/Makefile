KLIN ?= klin
ROOT := ../..

.PHONY: emit clean

emit: out/smoke.c

out/smoke.c: smoke.kl $(wildcard $(ROOT)/waveshare_pico_lcd_114/*.kl)
	@mkdir -p out
	@case "$(KLIN)" in \
	  *.dart) dart run "$(KLIN)" --emit-c smoke.kl ;; \
	  *) "$(KLIN)" --emit-c smoke.kl ;; \
	esac

clean:
	rm -rf out
