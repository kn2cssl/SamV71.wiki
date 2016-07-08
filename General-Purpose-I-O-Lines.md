# General-Purpose I/O Lines
The SAM V71 features both general purpose I/Os (GPIO) and system I/Os. GPIOs can have alternate functionality
due to multiplexing capabilities of the PIO controllers. The same PIO line can be used, whether in I/O mode or by
the multiplexed peripherals. System I/Os include pins such as test pins, oscillators, erase or analog inputs.

General-purpose (GPIO) lines are managed by PIO Controllers. All I/Os have several **input or output modes** such
as **pull-up** or **pull-down**, **input Schmitt triggers**, **multi-drive** (open-drain), **glitch filters** , **debouncing** or **input change
interrupt**. Programming of these modes is performed independently for each I/O line through the PIO controller
user interface.

Typical pull-up and pull-down value is **100 kΩ**
for all I/Os.


## Description


The Parallel Input/Output Controller (PIO) manages up to 32 fully programmable input/output lines. Each I/O line
may be dedicated as a general-purpose I/O or be assigned to a function of an embedded peripheral. This ensures
effective optimization of the pins of the product.
Each I/O line is associated with a bit number in all of the 32-bit registers of the 32-bit wide user interface.
Each I/O line of the PIO Controller features:

 An input change interrupt enabling level change detection on any I/O line.

 Additional Interrupt modes enabling rising edge, falling edge, low-level or high-level detection on any I/O
line.

 A glitch filter providing rejection of glitches lower than one-half of peripheral clock cycle.

 A debouncing filter providing rejection of unwanted pulses from key or push button operations.

 Multi-drive capability similar to an open drain I/O line.

 Control of the pull-up and pull-down of the I/O line.

 Input visibility and output control.

:point_up: For detailed description of Parallel Input/Output Controller please refer to [SAMV71 data sheet](http://www.atmel.com/devices/ATSAMV71Q21.aspx).


##I/O Line or Peripheral Function Selection
As a default a pin is an I/O line. For using a pin in a certain peripheral you can use one of these:

1. From GPIO service (ioport.h)

```
ioport_set_pin_mode(PIO_PC26_IDX, IOPORT_MODE_MUX_B);
    
ioport_disable_pin(PIO_PC26_IDX);
```
    
  It first selects peripheral B for PIO_PC26 and then disables GPIO and gives peripheral B the permission of driving PIO_PC26.
  
2. From IOPORT service (pio.h)

```
pio_set_peripheral(PIOC,PIO_PERIPH_B,PIO_PC26);
```
### Before using ASF
:warning: Before using GPIO service you should enable PIOs. The following function enables all PIOs:

```
ioport_init();
```

:warning: Before using IOPORT service you should enable the PIO which you want to use. The following function enables a specific PIO:

```
sysclk_enable_peripheral_clock(ID_PIOC);
```

##General settings
1. GPIO service (ioport.h)

```
ioport_set_pin_mode(PIO_PC26_IDX,IOPORT_MODE_PULLDOWN);
```

Other modes : ```IOPORT_MODE_PULLUP``` , ```IOPORT_MODE_OPEN_DRAIN``` , ```IOPORT_MODE_GLITCH_FILTER``` , ```IOPORT_MODE_DEBOUNCE``` .

2. IOPORT service (pio.h)

```
void pio_set_schmitt_trigger(Pio *p_pio, const uint32_t ul_mask)
void pio_set_debounce_filter(Pio *p_pio, const uint32_t ul_mask,const uint32_t ul_cut_off)
void pio_set_multi_driver(Pio *p_pio, const uint32_t ul_mask,const uint32_t ul_multi_driver_enable)
void pio_pull_down(Pio *p_pio, const uint32_t ul_mask,const uint32_t ul_pull_down_enable)
void pio_pull_up(Pio *p_pio, const uint32_t ul_mask,const uint32_t ul_pull_up_enable)
```
example : ``pio_set_schmitt_trigger(PIOC,PIO_PC26)``

