CC := arm-none-eabi-gcc
CFLAGS := -mcpu=cortex-m0plus -mthumb -ffreestanding -Os -ffunction-sections -fdata-sections
LDFLAGS := -T linker.ld -Wl,--gc-sections --specs=nano.specs -nostartfiles

KLIN ?= klin
ROOT := ../..
NAME := lcd_rects

.PHONY: all emit elf clean deps

all: emit

deps:
	@case "$(KLIN)" in \
	  *.dart) dart run "$(KLIN)" get github/klin-lang/machine_rp@v0.11.0 ;; \
	  *) "$(KLIN)" get github/klin-lang/machine_rp@v0.11.0 ;; \
	esac

emit: out/$(NAME).c

out/$(NAME).c out/$(NAME).link: $(NAME).kl $(wildcard $(ROOT)/waveshare_pico_lcd_114/*.kl)
	@mkdir -p out
	@case "$(KLIN)" in \
	  *.dart) dart run "$(KLIN)" --emit-c $(NAME).kl ;; \
	  *) "$(KLIN)" --emit-c $(NAME).kl ;; \
	esac

elf: $(NAME).elf

$(NAME).elf: linker.ld out/$(NAME).c out/$(NAME).link
	$(CC) $(CFLAGS) -I. $(LDFLAGS) $$(cat out/$(NAME).link) out/$(NAME).c -o $@

clean:
	rm -rf out $(NAME).elf
