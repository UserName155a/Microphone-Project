# Parts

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
* ### Low-pass
>
> Allows signal under a certain threshold to pass while blocking ones over said threshold.
>
> Since electric hums are around 60 hertz and human voice ends at ~90 hertz, I think a cutoff at ~80 hertz is enough for voices to be heard at low frequencies
>
* ### High-pass
>
> Allows signal above a certain threshold to pass while blocking ones under said threshold.
>
> Radio signals are around and over 50k hertz but human voice only reaches up to ~23k hertz so ~23k hertz should be enough.
>
## Pre-amp
>
> The electricity that comes out of the mic is very small so I need something to increase power to a usable level, which is what the pre-amp is for.
>
> I'm keeping my eyes on the MCP6002 (MCP6002-I/P) from Microchip Technologies on [DigiKey](https://www.digikey.com/short/42wzb549)
>
> This pre-amp also turns out to be a op-amp, which allows me to not worry about designing or implementing a filter circuit that I actually barely understand.
>
## Power
* ### Charging
>
> I'll be using the MCP73831T-2ACI/OT from Microchip Technologies on [DigiKey](https://www.digikey.com/short/fnnjpc3f) to charge the LiPo battery I'll use this this device as it is really inconvenient to take out the battery to charge.
>
* ### Voltage regulation
>
> I'll use the MCP1700-3302E/TO from Microchip Technologies on [DigiKey](https://www.digikey.com/short/n82bzdtd) (lots of Microchip it seems) for the linear regulator as it is the simplest option
