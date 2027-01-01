## TO-DO

* Calculate MFB resistor and capacitor values
* Make schematics
* Get it tested in LTSpice
* Create PCB and production files
* Figure out how to buy it for real world testing and pray that it works first time


## Microphone
* ### ECM vs MEMS
> 
> Although the world is changing rapidly from ECM to MEMS microphones in modern electronics, for this application, I believe ECMs are better.
> 
> While I do believe MEMS mics are much better with sound quality, but the fact that unidirectional MEMS mics aren't as widely available as well as them being mostly SMT makes me prefer ECMs more. (I also just like how ECMs look)
> 
> The part I want to use is the CMC-9745-37T3 from Same Sky (part number 102-5636-ND) on [DigiKey](https://www.digikey.com/short/nwqw0q2h)

## Analog Filters
>
> From what I know, electromagnetic noise is around 60 hertz for us in NY and voices can stretch up to ~20k hertz
>
> Formula for cutoff thresholds:
>
> F_c = (1)/(2(pi)RC)
>
> For the filters, I think using MFB (multi-feedback) filters are a good choice as the drop off is sharp compared to passive filters. 

* ### Low-pass
>
> Allows signal under a certain threshold to pass while blocking ones over said threshold.
>
> Since electric hums are around 60 hertz and human voice ends at ~90 hertz, I think a cutoff at ~80 hertz is enough for voices to be heard at low frequencies

* ### High-pass
>
> Allows signal above a certain threshold to pass while blocking ones under said threshold.
>
> Radio signals are around and over 50k hertz but human voice only reaches up to ~23k hertz so ~23k hertz should be enough.

## Notch filter at 120 and 180 hertz
>
> The electric hum at 60hz from US AC wires is often accompanied by the 120 and 180 hertz.
>
> The Twin-T notch filter can be used to remove or nullify this hum, but it would effect the vocals. Because of this, I won't be implementing this.

## 3.5mm headphone jack
>
> A place to plug a wired headset/earphones in to listen to raw audio
>
> There will be a potentiometer so you can tune volume up or down so you don't pop your ear drums
>
> You can also have a TRRS to TRRS connector for this so you can connect to devices.

## Known caveats 
>
> There will definitely have noticeable background noise as they (background noise) will share frequency with vocals.

## Power
* ### Charging
>
> I'll be using the MCP73831T-2ACI/OT from Microchip Technologies on [DigiKey](https://www.digikey.com/short/fnnjpc3f) to charge the LiPo battery I'll use this this device as it is really inconvenient to take out the battery to charge.
>
> This system should also function without a LiPo by running off

* ### Voltage regulation

> I'll use the MCP1700-3302E/TO from Microchip Technologies on [DigiKey](https://www.digikey.com/short/n82bzdtd) (lots of Microchip it seems) for the linear regulator as it is the simplest option.



> It would be nice if I can buy a premade board for cheap that has the charging IC and the voltage regulator as to avoid soldering SMT components (especially the USB port)
>
> Or I can get them at JLCPCB with the PCB + Assembly as a separate board so I don't need to buy the power related parts repeatatively
