This project OpenSource, any advanced user may want to build their own board from scratch.
The board is mostly SMD, with a few through hole components.

### Assembly
The recommended way is to get the SMD assembly done by your favorite PCB printer and add the through hole components by yourself.
I'm using JLBPCB for this project but there isn't anything specific so you may want to use your favorite one.

- The gerber archive is located in the [1.5.2 release](https://github.com/demik/quack/releases/tag/v1.5.2) (Quack_Mouse_Adapter_1.5.zip)
- For an ITXPlus variant build, you would rather use the correct gerber archive (Quack_Mouse_Adapter_for_ITXPlus_1.5.zip)
- The front and back panels for the cases are also here (Quack_front_panel_1.3.zip, Quack_back_panel_1.1.zip)
- You can still build the old revision (no BGA) [1.4.0 release](https://github.com/demik/quack/releases/tag/v1.4.0) (Quack_14_PCB.zip)
- The SMD BOM and placement files are located in the [EDA/SMT subfolder](https://github.com/demik/quack/tree/master/EDA/SMT)

### Through hole
A few components has been tested with the board, you can fin them on the following table:

| Connector | Brand | P/N | Notes |
|-|-|-|-|
| ADB | Lumberg | TM 0508 A/4 | |
| ADB | TE Connectivity | 5749263-1 | Nickel |
| ADB | TE Connectivity | 5749181-1 | Gold |
| Quadrature | TE Connectivity | 2301843-1 | |
| Quadrature | TRU Components | TC-6648084 | |

You also need a 2.54mm 4 pin header and an 3 positions, Off/On, DIP switch.
If it helps, here is a [Mouser Link](https://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=db5a02bc01)

### Flashing
Once assembled, the next step is to [flash](https://github.com/demik/quack/wiki/Flashing) the board