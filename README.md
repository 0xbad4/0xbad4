<!-- ============================================================
  Replace every USERNAME with your GitHub username.
  Repo name must equal your username (USERNAME/USERNAME), public.
============================================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,45:00ff9c,100:00b4ff&height=230&section=header&text=Badr%20Fadel&fontSize=64&fontColor=0d1117&fontAlignY=36&animation=fadeIn&desc=packets%20%C2%B7%20syscalls%20%C2%B7%20reverse%20engineering&descSize=18&descAlignY=58&descColor=0d1117" alt="Badr Fadel banner" width="100%" />

<a href="https://github.com/USERNAME">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=00FF9C&center=true&vCenter=true&width=760&height=48&lines=%24+whoami+%E2%86%92+CS+Master%27s+student+%C2%B7+Morocco;Low-level+software+%C2%B7+networking+%C2%B7+security;Reverse+engineering+%26+malware+analysis;Firmware+%C2%B7+forensics+%C2%B7+packet+analysis;Building+Quark%2C+a+small+embeddable+language;%24+sudo+learn+--more" alt="Typing animation" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=USERNAME&label=PACKETS+RECEIVED&color=00ff9c&style=flat-square&labelColor=0d1117" alt="Profile views" />
<img src="https://img.shields.io/github/followers/USERNAME?label=FOLLOWERS&style=flat-square&labelColor=0d1117&color=00b4ff&logo=github" alt="Followers" />
<img src="https://img.shields.io/github/stars/USERNAME?label=STARS&style=flat-square&labelColor=0d1117&color=00ff9c&logo=github" alt="Stars" />
<img src="https://img.shields.io/github/last-commit/USERNAME/USERNAME?label=LAST+SYNC&style=flat-square&labelColor=0d1117&color=00b4ff" alt="Last sync" />
<img src="https://img.shields.io/badge/LOCATION-RABAT%2C%20MA-0d1117?style=flat-square&labelColor=0d1117&color=00ff9c" alt="Location" />

</div>

<br/>

## `$ nmap -sV -p 22,53,80,443,1337 badr`

```console
Starting Nmap scan against badr ...

PORT      STATE  SERVICE     VERSION
22/tcp    open   whoami      Badr Fadel · CS Master's student (2I2S), Mohammed V University, Rabat
53/tcp    open   interests   low-level dev · network security · firmware · forensics · RE & malware analysis
80/tcp    open   learning    Crafting Interpreters · reverse engineering books · packet analysis
443/tcp   open   contact     secure channel → bottom of this page
1337/tcp  open   building    Quark · small embeddable language · raw syscalls, no libc

Service detection performed. 5 services up, 0 filtered.
```

<br/>

## `$ traceroute --topology badr`

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0d1117','primaryTextColor':'#00ff9c','primaryBorderColor':'#00ff9c','lineColor':'#00b4ff','secondaryColor':'#111827','tertiaryColor':'#0d1117','fontFamily':'monospace'}}}%%
graph LR
    ME(["badr"]):::core

    ME --- SYS["low-level<br/>systems"]
    ME --- NET["networking<br/>& security"]
    ME --- RE["reverse engineering<br/>& malware analysis"]
    ME --- FW["firmware<br/>& forensics"]

    SYS --- QK["Quark<br/>language"]
    SYS --- QML["Quickshell / QML<br/>desktop tools"]
    NET --- SOCK["sockets &<br/>packet analysis"]
    RE --- BOOK["books &<br/>practice"]
    FW --- EMB["embedded<br/>internals"]

    classDef core fill:#00ff9c,stroke:#00ff9c,color:#0d1117;
```

<br/>

## `$ cat /proc/stack` · focus map by OSI layer

| Layer | Name | What I work on / study |
| :---: | :--- | :--- |
| **L7** | Application | Quark interpreter, Quickshell/QML desktop tools, Python agents with local LLMs |
| **L6** | Presentation | Parsers, binary formats, encodings |
| **L5** | Session | Protocol state machines, TLS basics |
| **L4** | Transport | TCP/UDP socket programming |
| **L3** | Network | Addressing, routing, packet captures |
| **L2** | Data link | Ethernet framing, ARP, VLAN concepts |
| **L1** | Physical | Firmware and embedded hardware, forensics at the lowest level |

<br/>

## `$ ls ~/toolbox`

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,py,bash,js,qt,linux,git,vim,sqlite&theme=dark" alt="Languages and core tools" />
<br/><br/>
<img src="https://img.shields.io/badge/Wireshark-0d1117?style=flat-square&logo=wireshark&logoColor=00ff9c&labelColor=0d1117&color=1f2a37" alt="Wireshark" />
<img src="https://img.shields.io/badge/Kali%20Linux-0d1117?style=flat-square&logo=kalilinux&logoColor=00b4ff&labelColor=0d1117&color=1f2a37" alt="Kali Linux" />
<img src="https://img.shields.io/badge/Hyprland-0d1117?style=flat-square&logo=hyprland&logoColor=00ff9c&labelColor=0d1117&color=1f2a37" alt="Hyprland" />
<img src="https://img.shields.io/badge/Ollama-0d1117?style=flat-square&logo=ollama&logoColor=00b4ff&labelColor=0d1117&color=1f2a37" alt="Ollama" />
<img src="https://img.shields.io/badge/GNU%20Bash-0d1117?style=flat-square&logo=gnubash&logoColor=00ff9c&labelColor=0d1117&color=1f2a37" alt="Bash" />

</div>

<br/>

## `$ git log --pretty=featured`

<div align="center">

<a href="https://github.com/USERNAME/quark">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=USERNAME&repo=quark&title_color=00ff9c&text_color=c9d1d9&icon_color=00b4ff&bg_color=0d1117&border_color=1f2a37&hide_border=false" alt="quark" />
</a>
<a href="https://github.com/USERNAME/hyprtodo">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=USERNAME&repo=hyprtodo&title_color=00ff9c&text_color=c9d1d9&icon_color=00b4ff&bg_color=0d1117&border_color=1f2a37&hide_border=false" alt="hyprtodo" />
</a>
<a href="https://github.com/USERNAME/hyprimgl-appimage-launcher">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=USERNAME&repo=hyprimgl-appimage-launcher&title_color=00ff9c&text_color=c9d1d9&icon_color=00b4ff&bg_color=0d1117&border_color=1f2a37&hide_border=false" alt="hyprimgl-appimage-launcher" />
</a>

</div>

<br/>

## `$ systemctl status badr --now`

- **Building:** Quark, a lightweight embeddable scripting language with no libc, raw syscalls only
- **Reading:** *Crafting Interpreters* (part 2) and reverse engineering material
- **Tinkering:** a Hyprland desktop with Quickshell/QML tools, local LLM agents, narrated explainer videos
- **Studying:** Master's in Systems Security Engineering (2I2S), Mohammed V University, 2026–2028
- **Looking for:** an internship in systems, networking or security

<br/>

## `$ tail -f /var/log/github-activity`

<!--START_SECTION:activity-->
<!--END_SECTION:activity-->

<br/>

## `$ ./stats --live`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=USERNAME&show_icons=true&hide_border=true&title_color=00ff9c&text_color=c9d1d9&icon_color=00b4ff&bg_color=0d1117&include_all_commits=true&count_private=true" height="165" alt="GitHub stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=USERNAME&layout=compact&hide_border=true&title_color=00ff9c&text_color=c9d1d9&bg_color=0d1117&langs_count=8" height="165" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=USERNAME&hide_border=true&background=0d1117&stroke=1f2a37&ring=00ff9c&fire=00b4ff&currStreakNum=00ff9c&sideNums=c9d1d9&currStreakLabel=00ff9c&sideLabels=c9d1d9&dates=8b949e" alt="Streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=USERNAME&bg_color=0d1117&color=00ff9c&line=00b4ff&point=ffffff&area=true&area_color=00ff9c&hide_border=true&custom_title=Contribution%20Traffic" alt="Contribution graph" width="95%" />

<br/>

<!-- Generated by .github/workflows/metrics.yml (lowlighter/metrics) -->
<img src="./github-metrics.svg" alt="Metrics generated from the GitHub API" width="95%" />

<br/>

<img src="https://github-profile-trophy.vercel.app/?username=USERNAME&theme=matrix&no-frame=true&no-bg=true&margin-w=12&column=7" alt="Trophies" />

</div>

<br/>

## `$ ./snake --eat contributions`

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/USERNAME/USERNAME/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/USERNAME/USERNAME/output/github-snake.svg" />
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/USERNAME/USERNAME/output/github-snake-dark.svg" />
</picture>
</div>

<br/>

## `$ fortune`

<div align="center">
<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=dark&bg_color=0d1117&quote_color=00ff9c&author_color=00b4ff&border_color=1f2a37" alt="Random developer quote" />
</div>

<br/>

## `$ ssh badr@contact`

<div align="center">

<a href="https://www.linkedin.com/in/USERNAME"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=00b4ff&labelColor=0d1117&color=1f2a37" alt="LinkedIn" /></a>
<a href="mailto:you@example.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=00ff9c&labelColor=0d1117&color=1f2a37" alt="Email" /></a>
<a href="https://github.com/USERNAME"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=ffffff&labelColor=0d1117&color=1f2a37" alt="GitHub" /></a>

<br/><br/>

```console
Connection to badr closed.
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,45:00ff9c,100:00b4ff&height=110&section=footer" alt="Footer" width="100%" />

</div>
