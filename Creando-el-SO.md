# Creacion del Sistema Operativo

Conjunto de órdenes y programas que controlan los procesos básicos de una computadora y permiten el funcionamiento de otros programas.

**GNU GRUB (GNU GRand Unified Bootloader) **
Es un gestor de arranque múltiple, desarrollado por el proyecto GNU que nos permite elegir qué Sistema Operativo arrancar de los instalados


Creamos una carpeta que será el root de nuestro sistema operativo y allí creamos la carpeta /boot/grub

    mkdir nextroot && cd nextroot

    mkdir -p boot/grub

Allí creamos el fichero grub.cfg de la siguiente manera:

    menuentry "TEDOS" {
    echo "Booting TEDOS"
    multiboot /next/START.ELF
    boot
    }

El contenido de kernel.asm será:

    .text
    .globl start
    start:
    jmp multiboot_entry
    .align 4
    multiboot_header:
    .long 0x1BADB002
    .long 0x00000003
    .long -(0x1BADB002+0x00000003)
    multiboot_entry:
    movl $(stack + 0x4000), %esp
    call TEDOS_Main
    loop: hlt
    jmp loop
    .section ".bss"
    .comm stack,0x4000


Más tarde llamamos a TEDOS_Main que es nuestra función en C del kernel. En el loop hacemos un halt para parar el ordenador. Esto se compila con:

    as -o kernel.o -c kernel.asm


Creamos un fichero llamado NextKernel_Main.c con el siguiente contenido:

    int NextKernel_Main()
    {
    char *str = "TEDOS Hola Somos el Grupo Debian", *ch;
    unsigned short *vidmem = (unsigned short*) 0xb8000;
    unsigned i;
    for (ch = str, i = 0; *ch; ch++, i++)
    vidmem[i] = (unsigned char) *ch | 0x0700;
    return 0;
    }


Con esto manipulamos directamente la memoria VGA y caracter a caracter lo vamos escribiendo. Compilamos desactivando la stdlib:

    gcc -o TEDOS_Main.o -c TEDOS_Main.c -nostdlib -fPIC -ffreestanding



Esto se hace con un linker script. Creamos link.ld:

    ENTRY(start)
    SECTIONS
    {
    . = 0x00100000;
    .multiboot_header :
    {
    *(.multiboot_header)
    }
    .text :
     {
    code = .; _code = .; __code = .;
    *(.text)
    . = ALIGN(4096);
    }
    .data :
    {
    data = .; _data = .; __data = .;
    *(.data)
    *(.rodata)
    . = ALIGN(4096);
    }
    .bss :
    {
    bss = .; _bss = .; __bss = .;
    *(.bss)
    . = ALIGN(4096);
    }
    end = .; _end = .; __end = .;
    }


Con esto definimos la posición de cada sección y el punto de entrada, start, que hemos definido en kernel.asm. Ahora ya podemos unir todo este mejunje:

    gcc -o START.ELF kernel.o TEDOS_Main.o -Tlink.ld -nostdlib -fPIC -ffreestanding -lgcc


Vamos al directorio superior y llamamos a una utilidad de creación ISOs con GRUB llamada grub-mkrescue

    grub-mkrescue -o nextdivel.iso nextroot







