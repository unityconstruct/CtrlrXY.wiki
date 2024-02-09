Successfully built `ctrlr-5.6.0:master` & `CtrlrX-latest:master`
### Version links?
- Ran into what I think is a known 'MIDI not implemented' situation with the tip revisions.
  - for Standalone that is
  - **Note:** might be that MIDI issue only matters for standalone with VST Host providing ports
    - so designing PANELS and export to VST are unaffected by lack of MIDI ports in standalone runtime
- Parsing the board in pursuit of 'due diligence', found 3/4 releases commonly mentioned.
- The more I look at it the more I'm getting turned around on where to pull code from for the various releases
  - though I think I understand 2 versions _(that are mentioned less for the various workflows)_
- **Anyone have links to these versions?**

### Version usage
- saw some conversations about working around the version limitations, based on needed target

_table under dev_
| Feature | Operation | mac | pc | Comment |
| -- | -- | -- | -- | -- |
| VST3 | PANEL DEV | `5.6.23+`  | `5.6.23+`  |  |
| VST3 | PANEL EXPORT | `5.6.23+`  | `5.6.23+` | VST3 builds require at least the Ctrlr version moddified by @jmechnich to work properly with xcode. <br/> https://github.com/jmechnich/ctrlr/releases/tag/5.6-f452347 |
| VST2 | PANEL DEV | PC: `5.3.201` | MAC: `5.3.198` |  |
| VST2 | PANEL EXPORT | PC: `5.3.201` | MAC: `5.3.198` |  |
| AU | PANEL DEV | PC: `5.3.201` | MAC: `5.3.198` |  |
| AU | PANEL EXPORT | PC: `5.3.201` | MAC: `5.3.198` |  |
| STANDALONE | PANEL EXPORT | PC: `5.3.201` | MAC: `5.3.198` |  |
| STANDALONE | PANEL EXPORT | PC: `5.3.201` | MAC: `5.3.198` |  |
| CTRLR | DEV | `CtrlrX-5.6.29` | `CtrlrX-5.6.29` |  |
|  | PANEL |  |  |  |

- My takeways
  - VST3: PANEL DEV: `6.0.26` _(to pick up JUCE or other enhancements + stability.. BUT, no MIDI(?))_
    - requires project rebuild to pick up VST3 instrument names, etc
  - VST3: PANEL EXPORT: `Ctrlr-5.6.23`,`CtrlrX-5.6.28`
  - VST2: PANEL DEV: PC: `5.3.201` | MAC: `5.3.198` 
  - VST2: PANEL EXPORT: PC: `5.3.201` | MAC: `5.3.198`
  - AU: PANEL DEV: `5.3.201` | MAC: `5.3.198`
  - AU: PANEL EXPORT: `5.3.201` | MAC: `5.3.198`
  - STANDALONE: PANEL DEV: `5.3.201` | MAC: `5.3.198`
  - STANDALONE: PANEL EXPORT: `5.3.201` | MAC: `5.3.198`
  - CTRLR DEV: Latest development work is at CtrlrX-`5.6.29`



### Old-Old Official Builds_(ctrlr.org)_
- https://ctrlr.org/nightly/?C=M;O=D
### New-Old Official Releases _(github)_
- https://github.com/RomanKubiak/ctrlr/releases

<hr/>

### Current Tip Revisions [as of 2024-01-29] :
- ctrlr - `5.6.0`= `5.6.23`
- CtrlrX - `5.6.28` _(forked from `5.6.23`)_ _( master merge a few days ago )_


### Ctrlr Versions

_table under dev_

| Repo | Version | Lua | JUCE | Features | Comment |
| -- | -- | -- | -- | -- | -- |
| Ctrlr | `5.3.198` | ???? | ????? | VST2.4,STANDALONE | for MAC |
| Ctrlr | `5.3.201` | ????,| ????? | VST2.4,STANDALONE | for PC |
| Ctrlr | `5.6.0` | `5.1.4` | `6.0.8` |  |  |
| Ctrlr | `5.6.0` | `5.1.4` | `6.0.8` |  |  |
| Ctrlr | `5.6.23` | `5.1.4` | `6.0.8` |  |  |
| CtrlrX | `5.6.28` | `5.1.4` | `6.0.8` |  |  |
| Ctrlr | `6.0.26` | `5.1.4` | `6.0.8` |  |  |


- `6.0.26` - _(likely only available as executable binaries)_
- `5.6.28` _(CtrlrX: master:latest (as of 2024-01-29))_
  - fork of Ctrlr: 5.6.23
  - [master branch](https://github.com/damiensellier/CtrlrX)
  - VST3 support
- `5.6.23` _(= `5.6.0`)_
  - [master branch](https://github.com/RomanKubiak/ctrlr)

- `5.6.0`  _(ctrlr - 5.6.0 tag is on commit, not a release)_
  - VST3 support
- `5.6.1` _(DMG ONLY release for mac)_
  - [5.6.0 Release Page](https://github.com/RomanKubiak/ctrlr/releases/tag/5.6.0)
  - [Ctrlr-5.6.1.dmg](https://github.com/RomanKubiak/ctrlr/releases/download/5.6.0/Ctrlr-5.6.1.dmg)
- `5.3.201` _(likely only available as executable binaries)_
  - VST2/Standalone for PC
- `5.3.198`
  - VST2/Standalone for MAC


# CTRLR 5.6.0: Lua 5.14: References
- [Lua 5.0] 
  - [The official Lua site](https://www.lua.org/start.html)
  - [The official Lua 5.0 HTML manual: Programming in Lua](https://www.lua.org/manual/5.0/)
  - [The 'official' Lua 5.0 PDF version: Programming in Lua](https://archive.org/details/programminginlua0000ieru)
- [Lua 5.1.1] 
  - [Wiley Beginning Lua Programming](https://archive.org/details/manualzilla-id-7144032/mode/2up)



<hr/>
### Comments

## CtrlrX - `5.6.29` - new features related to the GUI lookandfeel_v4
- working on mac/intel

## CtrlrX - `5.6.28` - Canvas/Panel size/scrollbar fix
- the xlinker to give the extra space required for ilok is always added to the jucer file in the xcode mac settings :
`-Xlinker -headerpad -Xlinker 800`

## `5.6.23` - VST3
- If you want VST3, the only option is `5.6.23`, and you will need to recompile it to bake in the plugin name and manufacturer. The binaries are available here - https://godlike.com.au/index.php?id=361
- Develop in stable version, compile VST3 in this version

### benefits
#### What are the benefits of `5.6.23`?
- I only use `5.3.201`. There are documented workarounds for `5.3.201` so it’s very stable for my needs.
  - That's my question, my experience is that under v`5.3.201` all the scripts on "luaModulatorValueChange" get triggered on panel startup but with v`5.6.23` they do not ???
- Scripts don’t get triggered on startup using my code in the other post in `5.3.201` for me at least.
  - … Timer Script "unBlock" does NOT get triggered when your Panel is loaded into v`5.6.23`
- To trigger the unblock function in `5.6.23` maybe take it out of the hidden uiButton and set the timer in an init() script and make the delay 1000ms or something big?
#### I'm using `5.6.23` only to generate VST3 Restricted Instances, which I have now got to work, but that's a whole different topic!
- In the end I have a `5.6.23` specific panel where I just do something very similar to running the Timer from the init() script like you say, and that seems to work fine.
- It just seems a fundamental difference in the way the 2 versions work and wondered if anyone else had noticed?
#### testing it
- I just tried creating a simple panel with a function that sets a uiSlider to value 127. The function doesn't seem to trigger at all when I load the panel like it would in `5.3.201`
  - Exactly, fundamentally different behaviour on Panel Load!


## `6.0.26` - Stable for development
- If you are building VST3 with this, I recommend developing with `6.0.26` which is more stable. `5.6.23` will crash without showing why, unless you manually invoke functions in protected space using Assert. Once code is working, test it in `5.6.23` and then render out your VST3's

## `5.3.201`/5.3.198 - stable releases
- If you just want AU, standalone and VST2, then `5.3.201`/5.3.198 is the way to go.

## `5.6.23` and `6.0.26` - \n
- The main differences are that `5.6.23` and `6.0.26` require an extra option "\n" at the end of writeFileAsText and they won't allow tables to be used as inputs to make MIDI messages. You need to cast them as memoryBlocks first (or convert to strings)

## #162 
https://github.com/RomanKubiak/ctrlr/discussions/162
- Yes, you see it right. I was confudsed too, Roman explained it somewhere but I don't know where exactly. Version numbering got back from 6.x to 5.5. The newest v5.6.x tries to make the transition to JUCE v6.x so it is still in early state. For me v5.5.9 has some problems too, so I suggest staying on 5.3.201 or 6.0.26 for now.
- As I said on another thread I got bitten by this a year ago. 6.x changed the APIs. I developed a few panels. Hit a snag. "You should use 5.31". Ok ... bummer much of my code no longer works.
I will keep saying this until someone kindly tells me how to checkout a specific version - but if you build from source as I do on the Pi it isnt clear what one is building.
- I could be one of the guys who recommended v5.3.201. For a long time 5.3.201 looked like the only choice as developement got stuck in about 2017. Upgrade to new JUCE versions introduced more bugs than features. It looks a bit different now. I think v5.6 could develop to a mature state and could become the new preferred choice. It's cool that some other C++ developers are contributing to the project.

<hr/>

RE: CTRLR DEV
### I imagine there are at least 2 'active' tips various peeps are on: 
- 5.6+: for VST3/JUCE6.0.8, MIDI support disabled during the migration
- <5.6: for everything else
- CtrlrX seemed to have most recent updates
- 6.x: no idea where this is, what features are involved, or known issues rendering it tailored to a specific purpose.

### why I ask
- want to be able to build each project involved in the various workflows, to ensure I can make these available as needed
  - might want/need to patch/tweak projects to integrate features/fixes the community surfaces
- initially just want to develop panels until that's mastered - or minimally grasped _(thinking LUA & design patterns)_
- in the event I get up to speed and want to put hands on the CTRLR code
  - want to help myself by doing it in the correct project based on workflow/target
  - help the community & not spam boards with redundant stuff that's already been addressed
  - if I have something a value to add, it would be in the same project/version others are actively working in/on

i'm sure community grows tired of such lines of inquiry, so secondarily looking to aggregate the topic so future inquiry can be satisfied with a URL (a la Build Guides). Think I saw a NICE WIKI on CtrlrX, that might make a nice home for it... if not, I can fork and do all this there so folks aren't getting pinged on it.

<hr/>
## CtrlrX `5.6.28`
> Hi @unityconstruct , you're spot on.
> Most people working with VST2.4 only and standalone usually stick to 5.3.198 for mac and 5.3.201 for PC.
> Releasing VST2 plugins requires having the old SDK license agreement with steinberg.

> For anyone releasing VST3 the only way to go is with 5.6.23 and above.
> Releasing VST3 requires the current VST3 license agreement from Steinberg, it's just a matter of sending a signed pdf to them and you'll receive it countersigned a few days after and you'll be good to go.
> https://steinbergmedia.github.io/vst3_dev_portal/resources/VST3_License_Agreement.pdf

> VST3 builds require at least the Ctrlr version moddified by @jmechnich to work properly with xcode.
> https://github.com/jmechnich/ctrlr/releases/tag/5.6-f452347

> My version CtrlrX base on @jmechnich 5.6.23 is currently at v5.6.28 and has new features and bug fixes. The changelog is on the fork home page.
> https://github.com/damiensellier/CtrlrX

> Enjoy!

<hr/>
## iLok for OSX PACE copy protection
> One other consideration that's important to me is the iLok linker code for OSX to support PACE copy protection.
> One other thing I have noticed with VST3's built from the original 5.6.23 is there is an issue with the canvas and panel size in Windows. Has this been sorted in your latest CtrlrX version? I'm looking at doing some Windows VST3 builds again, and looking at the best current version to compile?
> I applaud all the development going on, I'm just struggling with which version is the best for VST3's right now.


<hr/>
## `5.6.28`, `5.6.29`
[588](https://github.com/RomanKubiak/ctrlr/discussions/588)
> Hi, the xlinker to give the extra space required for ilok is always added to my jucer file in the xcode mac settings :
> -Xlinker -headerpad -Xlinker 800

<img src="https://private-user-images.githubusercontent.com/55164385/303018644-8b451dc6-671f-4d4c-a040-d89e87f537c5.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDczNDQ5MDQsIm5iZiI6MTcwNzM0NDYwNCwicGF0aCI6Ii81NTE2NDM4NS8zMDMwMTg2NDQtOGI0NTFkYzYtNjcxZi00ZDRjLWEwNDAtZDg5ZTg3ZjUzN2M1LmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAyMDclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMjA3VDIyMjMyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWYzYmRiNThiYjNlOTMwZjY3Y2QxOWRkMjY2N2I0NDc1MmYwZjMwOTU0YjM1MzBkNjBmNGYyMmY3N2Y4MWQ5ODEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.HFPHTalhhYKIoEgD8hc3EuJ_yTORGjVcv93nW0QdPag" />
> xlinker
> The canvas and panel size (showing scrollers) have been fixed in my version 5.6.28. https://github.com/RomanKubiak/ctrlr/discussions/588. please Confirm this is what you're talking about.
> I released new version 5.6.29 with new features related to the GUI lookandfeel_v4, it's in test right now, it's working on mac intel and needs further testing on other port.

<hr/>

<hr/>

