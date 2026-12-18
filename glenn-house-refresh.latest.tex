% Glenn House Network Refresh: Discovery Findings and High-Level Design
% Build: pdflatex glenn-house-refresh.tex   (run twice)
% Speaker notes: uncomment ONE of the \setbeameroption lines below.
%
% Flow for the solution presentation (45 min, about 5 held for questions):
%   Slides 1-4    who is SHI, what we heard, what it means               (~8 min)
%   Slides 5-10   current state and high-level design                    (~15 min)
%   Slides 11-12  roadmap, risks and the business case                   (~7 min)
%   Slides 13-15  the final 10 minutes: summary, assumptions, next steps
%   Backup        BOM and circuits -- only if asked about cost or sizing
\documentclass[aspectratio=169,10pt]{beamer}

%\setbeameroption{show notes on second screen=right} % slides + notes side by side
%\setbeameroption{show only notes}                   % notes pages only

\usetheme[progressbar=frametitle,numbering=fraction]{metropolis}
\usepackage{appendixnumberbeamer} % backup slides don't count toward the main total
\usepackage[T1]{fontenc}
\usepackage[scaled=0.92]{helvet}
\renewcommand{\familydefault}{\sfdefault}
\usepackage{array}
\usepackage{booktabs}
\usepackage{tikz}
\usetikzlibrary{positioning,arrows.meta,calc,fit,shapes.geometric}
\usepackage{tcolorbox}
\usepackage{colortbl}
\setlength{\leftmargini}{1.1em}
\newcommand{\step}[3]{\begin{block}{{\color{ghTeal}#1}\quad #2}#3\end{block}}
\newenvironment{tightitems}{\begin{itemize}\setlength{\itemsep}{0pt}\setlength{\parskip}{0pt}}{\end{itemize}}

% ---------- Palette (matches the web deck) ----------
\definecolor{ghNavy}{HTML}{14213D}
\definecolor{ghPaper}{HTML}{F7F6F2}
\definecolor{ghTeal}{HTML}{1F7A8C}
\definecolor{ghTealLight}{HTML}{E3EEF1}
\definecolor{ghOrange}{HTML}{A94E1F}
\definecolor{ghOrangeLight}{HTML}{FBE9DE}
\definecolor{ghGray}{HTML}{4A5568}
\definecolor{ghGrayLight}{HTML}{ECEAE4}
\definecolor{ghGrayLine}{HTML}{9A968A}

% Set block style first so the colors below are not overridden.
\metroset{block=fill}
\setbeamercolor{normal text}{fg=ghNavy,bg=ghPaper}
\setbeamercolor{frametitle}{fg=ghPaper,bg=ghNavy}
\setbeamercolor{alerted text}{fg=ghOrange}
\setbeamercolor{example text}{fg=ghTeal}
\setbeamercolor{progress bar}{fg=ghTeal,bg=ghGrayLight}
\setbeamercolor{block title}{fg=ghNavy,bg=ghTealLight}
\setbeamercolor{block body}{fg=ghGray,bg=white}
\setbeamerfont{block title}{size=\small,series=\bfseries}
\setbeamerfont{block body}{size=\footnotesize}

\newcommand{\eyebrow}[1]{\vspace*{-0.6em}{\scriptsize\bfseries\color{ghTeal}\MakeUppercase{#1}}\par\smallskip}
\newcommand{\cue}{\par\smallskip\noindent\textbullet\ }
\newcommand{\kicker}[1]{{\color{ghTeal}\bfseries #1}\par}
\newcommand{\pain}[1]{{\scriptsize\bfseries\color{ghOrange}#1}}
\newcommand{\sub}{\scriptsize\mdseries\color{ghGray}}

% Shared diagram styles
\tikzset{
  box/.style={draw=ghTeal,fill=ghTealLight,rounded corners=3pt,minimum height=0.62cm,align=center,text=ghNavy,font=\footnotesize\bfseries},
  gbox/.style={box,draw=ghGrayLine,fill=ghGrayLight},
  obox/.style={box,draw=ghOrange,fill=ghOrangeLight},
  inet/.style={-{Stealth[length=2mm]},draw=ghOrange,line width=1.1pt},
  priv/.style={-{Stealth[length=2mm]},draw=ghTeal,line width=1.1pt},
  legacy/.style={-{Stealth[length=2mm]},draw=ghGrayLine,line width=1.1pt},
  remote/.style={-{Stealth[length=2mm]},draw=ghGray,line width=1.1pt,dashed},
}

% Roadmap lane: row, label, start month, end month, color
\newcommand{\lane}[5]{%
  \node[anchor=east,font=\footnotesize\bfseries,text=ghNavy] at (3.4,-#1) {#2};
  \fill[#5,rounded corners=2pt] (3.6+#3,-#1-0.32) rectangle (3.6+#4,-#1+0.32);}
\title{Glenn House network refresh}
\subtitle{Discovery findings and high-level design for LAN, wireless, SD-WAN and SASE}
\author{Jason Davis \textperiodcentered{} Network Engineer, SHI}
\date{}

\begin{document}

% =====================================================================
% 1. Cover + agenda
% =====================================================================
{\setbeamercolor{background canvas}{bg=ghNavy}
\begin{frame}[plain]
\color{ghPaper}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.52\textwidth}
  \vspace{2.5em}
  {\scriptsize\bfseries\color[HTML]{7CC6D6}SHI \textperiodcentered{} GLENN HOUSE DESIGN REVIEW}\par\medskip
  {\LARGE\bfseries Glenn House\\ network refresh}\par\medskip
  {\small\color[HTML]{C9D3E3} Discovery findings and high-level design for LAN, wireless, SD-WAN and SASE across six offices}\par\bigskip
  {\scriptsize\color[HTML]{A9B6CC} Jason Davis \textperiodcentered{} Network Engineer, SHI}
\end{column}
\begin{column}{0.42\textwidth}
  \vspace{2.5em}
  {\large\bfseries Agenda}\par\medskip
  \small
  \renewcommand{\arraystretch}{1.6}
  \begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.72\linewidth}r@{}}
  \arrayrulecolor[HTML]{34476B}\toprule
  Who is SHI & {\color[HTML]{7CC6D6}\bfseries 1 min}\\ \midrule
  What we heard, and what it means & {\color[HTML]{7CC6D6}\bfseries 7 min}\\ \midrule
  High-level design & {\color[HTML]{7CC6D6}\bfseries 15 min}\\ \midrule
  Roadmap, cost and risks & {\color[HTML]{7CC6D6}\bfseries 7 min}\\ \midrule
  Summary, assumptions, next steps & {\color[HTML]{7CC6D6}\bfseries 10 min}\\ \bottomrule
  \end{tabular}\par\smallskip
  {\scriptsize\color[HTML]{A9B6CC} About 5 minutes held for your questions along the way.\par}
\end{column}
\end{columns}
\end{frame}
}
\note{
\cue Thank them for the discovery session. ``Today is what we heard and the design it led to.''
\cue Confirm the agenda; promise the last 10 minutes for summary, assumptions, next steps, and invite questions as you go.
\cue Ask: ``Has anything changed since we last spoke?''
}

% =====================================================================
% 1b. Who is SHI
% =====================================================================
\newcommand{\stat}[2]{\begin{minipage}[t]{0.47\linewidth}{\LARGE\bfseries\color{ghTeal}#1}\par\vspace{1pt}{\scriptsize\color{ghGray}#2}\end{minipage}}
\begin{frame}{Who is SHI}
\eyebrow{About us}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.44\textwidth}
\stat{\$16B}{annual sales}\hfill\stat{7,000}{employees worldwide}\par\bigskip
\stat{1,000+}{technical resources}\hfill\stat{99\%}{customer retention}\par\bigskip
{\footnotesize\color{ghGray} Founded in 1989; North America, EMEA and Asia-Pacific, so London is covered locally. Premier-tier status with almost every leading hardware and software vendor.\par}
\end{column}
\begin{column}{0.52\textwidth}
\begin{block}{The largest minority- and woman-owned business in the US}
\begin{tightitems}
\item Nationally certified by NMSDC and WBENC
\item Led by co-founder, President and CEO Thai Lee since 1989
\item Purchases through SHI can count toward supplier diversity spend goals
\end{tightitems}
\end{block}
\begin{block}{What that means for Glenn House}
\begin{tightitems}
\item One partner for hardware, licensing and services across all six offices
\item Surveys, staging, deployment and lifecycle support for a team of four
\end{tightitems}
\end{block}
\end{column}
\end{columns}
\vfill
{\tiny\color{ghGrayLine} Source: shi.com/about, December 2026.\par}
\end{frame}
\note{
\cue Keep it to about a minute; this is context, not a pitch.
\cue Diversity: ``SHI is the largest minority- and woman-owned business in the US, certified by NMSDC and WBENC.''
\cue Ask: ``Does Glenn House or any of your clients track supplier diversity spend?'' Many architecture clients (public sector, universities, large corporates) do.
\cue Then move on: ``With that, here's what we heard from you.''
}

% =====================================================================
% 2. What we heard
% =====================================================================
\begin{frame}{What we heard}
\eyebrow{Discovery findings}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.315\textwidth}
\begin{block}{Confirmed in discovery}
\begin{tightitems}
\item Mac fleet, managed and authenticated through Intune
\item Most users are wired, not on Wi-Fi
\item MPLS is month to month
\item Remote users fail over between data centers by hand, after a maintenance email
\item Sites run on 1~Gbps circuits today
\end{tightitems}
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{From the brief}
\begin{tightitems}
\item About 5,000 staff; Dallas HQ and 5 branches; 2 data centers
\item End-of-life 3850s, Aironet APs, routers
\item No branch security; internet backhauled
\item NPS for Wi-Fi; SolarWinds; Microsoft 365 and Azure
\item A network team of four
\end{tightitems}
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{Still to validate}
\begin{tightitems}
\item A second carrier at every office
\item Devices that can't do 802.1X
\item Closet power, cabling, UPS
\item Client data rules for London
\item Budget model
\end{tightitems}
\end{block}
\end{column}
\end{columns}
\end{frame}
\note{
\cue ``Here's what we heard, what came from the brief, and what we still need to confirm.''
\cue Lead with the manual failover. Light touch: ``Be honest, how many people actually read the maintenance emails?''
\cue Ask: ``Did I get anything wrong, or miss anything?''
}

% =====================================================================
% 3. Findings -> requirements
% =====================================================================
\begin{frame}{What it means for the design}
\eyebrow{Findings to design requirements}
\small
\renewcommand{\arraystretch}{1.1}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.40\textwidth}>{\raggedright\arraybackslash}p{0.56\textwidth}@{}}
\toprule
\textbf{We heard} & \textbf{So the design must}\\ \midrule
Remote failover is manual, by email & Fail over automatically, with no action from users\\ \midrule
MPLS is month to month & Move one site at a time; savings start at each cutover\\ \midrule
Most users are wired & Secure every switch port with 802.1X; size Wi-Fi for coverage\\ \midrule
Macs are managed and authenticated in Intune & Reuse the Intune certificates for wired and Wi-Fi 802.1X, with no new endpoint tool\\ \midrule
Four people run six offices & Run from one dashboard, with templates and zero-touch setup\\ \midrule
No branch security; backhaul & Break out locally at every office, with cloud security\\ \midrule
End-of-life switching, Wi-Fi, routing & Replace all three on one platform\\ \bottomrule
\end{tabular}
\end{frame}
\note{
\cue This slide is the bridge: every design slide that follows answers one row.
\cue Read the left column; let the right column land. About 2 minutes.
\cue ``If any of these requirements is wrong, the design changes, so tell me now.''
}

% =====================================================================
% 4. Current state
% =====================================================================
\begin{frame}{Today: everything runs through the data centers}
\eyebrow{Current state}
\centering
\begin{tikzpicture}[node distance=0.3cm]
\node[gbox,minimum width=3.2cm,minimum height=1.5cm] (office) at (1.7,0)
  {Each office\\[-1pt]{\sub 3850 stacks \textperiodcentered{} Aironet APs}\\[-3pt]{\sub ISR router}};
\node[gbox,ellipse,minimum width=2.4cm,minimum height=1.2cm] (mpls) at (5.0,0)
  {MPLS\\[-1pt]{\sub month to month}};
\node[gbox,minimum width=3.4cm,minimum height=1.1cm] (dal) at (8.6,0.95)
  {Dallas DC\\[-1pt]{\sub Firewalls \textperiodcentered{} WLCs \textperiodcentered{} NPS \textperiodcentered{} VPN}};
\node[gbox,minimum width=3.4cm,minimum height=1.1cm] (phx) at (8.6,-0.95)
  {Phoenix DC\\[-1pt]{\sub VPN}};
\node[gbox,minimum width=2.6cm] (inet) at (12.2,0.95) {Internet + M365};
\node[gbox,minimum width=2.6cm,minimum height=0.9cm] (users) at (12.2,-0.95)
  {Remote users\\[-1pt]{\sub about 2,100 (est.)}};
\draw[legacy] (office.east) -- (mpls.west);
\draw[legacy] (mpls.east) -- ++(0.35,0) |- (dal.west);
\draw[legacy] (mpls.east) -- ++(0.35,0) |- (phx.west);
\draw[inet] (dal.east) -- (inet.west);
\draw[remote] (users.north west) -- (dal.south east);
\draw[remote] (users.west) -- (phx.east);
\end{tikzpicture}

\vspace{0.9em}
\footnotesize
\begin{columns}[T,onlytextwidth]
\column{0.31\textwidth}\pain{1}\enspace Office internet hairpins through Dallas, adding delay to every SaaS and Teams session
\column{0.31\textwidth}\pain{2}\enspace Controllers, NPS and VPN sit in the data centers: more to run, and a WAN dependency
\column{0.31\textwidth}\pain{3}\enspace Remote users pick a data center, and switch by hand when an email tells them to
\end{columns}
\end{frame}
\note{
\cue Keep it short: ``Here's today as we understand it; correct me if I've drawn anything wrong.''
\cue Point to the three numbered problems; the target design removes each one.
\cue If they say the VPN is only in Dallas, or works differently, update the drawing on the spot.
}

% =====================================================================
% 5. Target architecture
% =====================================================================
\begin{frame}{Target: local breakout, private apps over SD-WAN}
\eyebrow{High-level design \textperiodcentered{} one Meraki dashboard on Catalyst hardware}
\centering
\begin{tikzpicture}[node distance=0.28cm,box/.append style={minimum width=3.0cm}]
% Office column
\node[box] (ap) {Wi-Fi 7 APs (coverage)};
\node[box,below=of ap] (sw) {Catalyst switches, 802.1X};
\node[box,below=of sw] (mx) {MX SD-WAN pair};
\node[gbox,below=of mx] (hci) {Local servers};
\node[draw=ghGrayLine,dashed,rounded corners=6pt,inner sep=7pt,fit=(ap)(hci),
      label={[font=\scriptsize,text=ghGray]below:Each office (HQ + 5 branches)}] (office) {};
% Middle column
\node[obox,minimum height=1.25cm,right=1.7cm of ap.north east,anchor=north west,yshift=0.15cm] (sse)
  {Cisco Secure Access\\[-1pt]{\sub Web gateway \textperiodcentered{} CASB \textperiodcentered{} DLP}\\[-2pt]{\sub Cloud firewall \textperiodcentered{} ZTNA}};
\node[box,minimum height=1.0cm,anchor=north] (hubs) at ($(sse.south)+(0,-1.55cm)$)
  {DC hubs (SD-WAN pairs)\\[-1pt]{\sub Dallas + Phoenix, automatic failover}};
% Right column
\node[gbox,right=1.2cm of sse] (inet) {Internet + Microsoft 365};
\node[gbox,minimum height=0.9cm,anchor=north] (users) at ($(inet.south)+(0,-0.55cm)$)
  {Remote users\\[-1pt]{\sub Secure Client on Macs}};
\node[gbox,anchor=north] (apps) at ($(hubs.north -| inet)+(0,0)$) {Data center apps};
\node[gbox,below=0.3cm of apps] (azure) {Azure (vMX)};
% Flows
\draw[inet] (mx.east) ++(0,0.08) -- ++(0.9,0) |- (sse.west);
\draw[inet] (sse.east) -- (inet.west);
\draw[priv,{Stealth[length=2mm]}-{Stealth[length=2mm]}] (mx.east) ++(0,-0.08) -- ++(0.7,0) |- (hubs.west);
\draw[priv] (hubs.east |- apps) -- (apps.west);
\draw[priv] (hubs.east) ++(0,-0.25) -- ++(0.6,0) |- (azure.west);
\draw[remote] (users.west) -- ++(-0.6,0) |- ($(sse.east)+(0,-0.35)$);
\draw[remote] (sse.south) -- (hubs.north);
\end{tikzpicture}

\vspace{0.6em}
\scriptsize
\begin{columns}[T,onlytextwidth]
\column{0.33\textwidth}\centering{\color{ghOrange}\bfseries Orange:} internet and SaaS, local breakout
\column{0.33\textwidth}\centering{\color{ghTeal}\bfseries Teal:} private apps over SD-WAN
\column{0.33\textwidth}\centering{\color{ghGray}\bfseries Gray, dashed:} remote users to data center, Azure and branch apps
\end{columns}
\end{frame}
\note{
\cue Put it next to the current-state slide in your head: the same parts, with the three problems gone.
\cue Orange: internet leaves locally; M365 ``Optimize'' traffic goes direct.
\cue Teal: data center and Azure traffic over SD-WAN tunnels; this is how MPLS retires.
\cue Gray: remote users connect to the nearest Secure Access location, then reach data center, Azure and branch apps over SD-WAN. The hubs fail over automatically.
\cue Dashboard outage: traffic keeps flowing on the last config.
}

% =====================================================================
% 6. LAN design: reference topologies
% =====================================================================
\begin{frame}{LAN: two reference designs, one template}
\eyebrow{High-level design \textperiodcentered{} LAN}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.50\textwidth}
\centering{\small\bfseries\color{ghNavy} Dallas HQ}\par\smallskip
\begin{tikzpicture}[font=\scriptsize]
\node[gbox,minimum width=1.5cm,font=\scriptsize] (ia) at (-1.1,0) {ISP A, 1G};
\node[gbox,minimum width=1.5cm,font=\scriptsize] (ib) at (1.1,0) {ISP B, 1G};
\node[box,minimum width=3.6cm] (mx) at (0,-1.0) {C8455-G2-MX pair};
\node[box,minimum width=3.6cm] (core) at (0,-2.0) {C9300X-24Y-M core pair\\[-1pt]{\sub routes the LAN}};
\foreach \f/\x in {1/-2.4,2/-0.8,3/0.8,4/2.4} {
  \node[gbox,minimum width=1.4cm,minimum height=0.85cm,font=\scriptsize\bfseries] (fl\f) at (\x,-3.3) {Floor \f\\[-1pt]{\sub 2 stacks}};
  \draw[ghGrayLine,line width=0.8pt] (core.south) -- (fl\f.north);
}
\draw[ghGrayLine,line width=0.8pt] (ia.south) -- (mx.north) (ib.south) -- (mx.north) (mx.south) -- (core.north);
\end{tikzpicture}
\end{column}
\begin{column}{0.46\textwidth}
\centering{\small\bfseries\color{ghNavy} Each branch}\par\smallskip
\begin{tikzpicture}[font=\scriptsize]
\node[gbox,minimum width=1.5cm,font=\scriptsize] (ia) at (-1.1,0) {ISP A, 1G};
\node[gbox,minimum width=1.5cm,font=\scriptsize] (ib) at (1.1,0) {ISP B, 1G};
\node[box,minimum width=3.6cm] (mx) at (0,-1.0) {MX105 pair};
\node[box,minimum width=3.6cm] (dist) at (0,-2.0) {C9300X-12Y-M pair\\[-1pt]{\sub routes the LAN}};
\node[gbox,minimum width=1.4cm,minimum height=0.85cm,font=\scriptsize\bfseries] (f1) at (-2.0,-3.3) {Floor 1\\[-1pt]{\sub 1 stack}};
\node[gbox,minimum width=1.4cm,minimum height=0.85cm,font=\scriptsize\bfseries] (f2) at (-0.4,-3.3) {Floor 2\\[-1pt]{\sub 1 stack}};
\node[gbox,minimum width=1.6cm,minimum height=0.85cm,font=\scriptsize\bfseries] (hci) at (1.5,-3.3) {Local servers\\[-1pt]{\sub 25G ports}};
\draw[ghGrayLine,line width=0.8pt] (ia.south) -- (mx.north) (ib.south) -- (mx.north) (mx.south) -- (dist.north)
  (dist.south) -- (f1.north) (dist.south) -- (f2.north);
\draw[ghGrayLine,line width=0.8pt] (dist.south) -- (hci.north);
\end{tikzpicture}
\end{column}
\end{columns}
\medskip
\begin{tcolorbox}[colback=white,colframe=ghTealLight,boxrule=0.6pt,arc=3pt,left=6pt,right=6pt,top=2pt,bottom=2pt]
\scriptsize
{\color{ghTeal}\bfseries Every floor:} Catalyst 9300-M stacks with 2$\times$10G uplinks, plus one C9300X-48HX-M for the APs (UPOE).\quad
{\color{ghTeal}\bfseries Every port:} 802.1X with the Intune certificates already in use; NPS at cutover, then Access Manager and Entra ID; MAC fallback for printers; Adaptive Policy groups, permissive then default-deny.\quad
{\color{ghTeal}\bfseries Monitoring:} the Meraki dashboard, and SolarWinds keeps polling over SNMPv3, syslog and NetFlow.
\end{tcolorbox}
\end{frame}
\note{
\cue Same pattern at every office: two links, an SD-WAN pair, a routed core or distribution pair, floor stacks.
\cue Branches: the switch pair routes, so traffic to local servers stays on the LAN at 25G and never crosses the MX.
\cue HQ: two stacks per floor because of the 8-switch stack limit.
\cue Identity in one breath: the Intune certificates already used for Wi-Fi now cover wired ports too; NPS on day one, Access Manager with Entra ID next.
\cue SolarWinds stays: ``your team keeps the tool it knows.''
}

% =====================================================================
% 7. Wireless design
% =====================================================================
\begin{frame}{Wireless: sized for coverage, not density}
\eyebrow{High-level design \textperiodcentered{} wireless}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.47\textwidth}
\begin{block}{Access points}
\kicker{Cisco Wi-Fi 7 (CW9176I), no controllers}
\begin{tightitems}
\item About 98 APs, down from about 116: meeting rooms, common areas, mobility
\item Final count from a predictive RF survey
\item Powered by UPOE from the floor's HX switch
\item The four data center controllers retire
\end{tightitems}
\end{block}
\end{column}
\begin{column}{0.49\textwidth}
\begin{block}{Three SSIDs, same at every office}
\renewcommand{\arraystretch}{1.15}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.27\linewidth}>{\raggedright\arraybackslash}p{0.66\linewidth}@{}}
\textbf{Corporate} & WPA3-Enterprise, 802.1X; Macs on 5 and 6 GHz\\
\textbf{Devices} & WPA2 with per-device keys, for gear that can't do 802.1X\\
\textbf{Guest} & Splash page, isolated, out through Secure Access\\
\end{tabular}
\end{block}
\end{column}
\end{columns}
\end{frame}
\note{
\cue Mostly wired, so Wi-Fi is for meeting rooms, guests, phones and people moving around. Fewer APs than today.
\cue 6 GHz needs WPA3, so older devices get their own SSID on 2.4 and 5 GHz.
\cue Recent Macs support 6 GHz, so they get the cleanest band.
\cue Guests are clients and consultants: isolated, and filtered like everyone else.
}

% =====================================================================
% 8. SD-WAN and migration
% =====================================================================
\begin{frame}{SD-WAN: retire MPLS one site at a time}
\eyebrow{High-level design \textperiodcentered{} WAN and migration}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.56\textwidth}
\centering
\begin{tikzpicture}[node distance=0.3cm]
\node[box,minimum width=2.6cm,minimum height=1.0cm] (new) at (0,0)
  {Migrated offices\\[-1pt]{\sub MX pair, 2 internet links}};
\node[box,minimum width=2.6cm,minimum height=1.0cm] (hubs) at (4.15,0)
  {DC hubs\\[-1pt]{\sub Dallas + Phoenix}};
\node[gbox,minimum width=2.6cm,minimum height=1.0cm] (old) at (4.15,-2.2)
  {Offices not yet moved\\[-1pt]{\sub still on MPLS}};
\draw[priv,{Stealth[length=2mm]}-{Stealth[length=2mm]}] (new.east) -- node[above=2pt,font=\scriptsize,text=ghTeal,fill=ghPaper,inner sep=1pt]{tunnels} (hubs.west);
\draw[legacy,{Stealth[length=2mm]}-{Stealth[length=2mm]}] (hubs.south) -- node[right,font=\scriptsize,text=ghGray]{MPLS} (old.north);
\node[font=\scriptsize,text=ghGray,align=center,text width=2.6cm] at (0,-2.2)
  {The hubs route between both networks until the last office moves};
\end{tikzpicture}
\end{column}
\begin{column}{0.40\textwidth}
\begin{block}{Design}
\begin{tightitems}
\item MX105 pair at each branch; C8455-G2-MX pairs at HQ and both hubs
\item Two diverse 1~Gbps internet links per site, both active
\item Hubs back each other up; vMX in Azure
\end{tightitems}
\end{block}
\begin{block}{Because MPLS is month to month}
\begin{tightitems}
\item No contract deadline to work around
\item Keep MPLS 30--60 days as a fallback, then cancel
\end{tightitems}
\end{block}
\end{column}
\end{columns}
\end{frame}
\note{
\cue Month to month is good news: no penalty, no deadline, and savings start at each cutover.
\cue During migration, every office can still reach every other: the hubs sit on both networks.
\cue Rollback for a site is just steering traffic back to MPLS.
\cue Circuit lead times set the pace, so order circuits first, especially London and New York.
}

% =====================================================================
% 9. SASE and remote access
% =====================================================================
\begin{frame}{Remote access: failover with no email required}
\eyebrow{High-level design \textperiodcentered{} SASE and remote access}
\footnotesize
\renewcommand{\arraystretch}{1.0}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.17\textwidth}>{\raggedright\arraybackslash}p{0.31\textwidth}>{\raggedright\arraybackslash}p{0.45\textwidth}@{}}
\toprule
 & \textbf{Today} & \textbf{With Cisco Secure Access}\\ \midrule
Where users connect & A VPN in Dallas or Phoenix, chosen by the user & The nearest Secure Access location, automatically\\ \midrule
Data center maintenance & Email, then each user switches by hand & SD-WAN hubs fail over on their own; users notice nothing\\ \midrule
What users reach & The network (to confirm) & Only the apps they need (zero trust); full VPN where required\\ \midrule
Device check & None (to confirm) & Intune-compliant Mac, through Entra Conditional Access\\ \midrule
Unmanaged devices & To confirm & Browser-based access to named apps, no client\\ \midrule
Apps at a branch & To confirm & Secure Access, then a hub, then the branch over SD-WAN, with the same per-app rules\\ \bottomrule
\end{tabular}\par\medskip
{\footnotesize{\color{ghTeal}\bfseries Same service at every office} for local breakout; Secure Client is pushed to the Macs through Intune.\par}
\end{frame}
\note{
\cue This is the headline finding, so slow down here.
\cue ``Today failover depends on people reading an email. With this, it depends on nothing.''
\cue The client on the Macs is Cisco Secure Client (formerly AnyConnect), deployed through Intune.
\cue No VPN concentrators to run or patch; the ones in the data centers retire.
\cue Brief's ask, ``remote access to each branch'': last row. Every branch's apps are reachable the same way.
\cue Why not VPN on the MX: hubs cap at about 1,500 sessions each, and sessions drop on failover.
}

% =====================================================================
% 11. Roadmap and risks
% =====================================================================
\begin{frame}{Roadmap: about 12 months, pilot first}
\eyebrow{Roadmap and risks \textperiodcentered{} timing set by circuit lead times}
\centering
\begin{tikzpicture}[x=0.82cm,y=0.37cm]
\foreach \m in {0,2,...,12} {
  \draw[ghGrayLine!50] (3.6+\m,0.4) -- (3.6+\m,-5.4);
  \node[font=\scriptsize,text=ghGray] at (3.6+\m,0.8) {M\m};
}
\lane{0}{Survey, design, order circuits}{0}{2}{ghTeal}
\lane{1}{Secure Access pilot (remote users)}{1}{3}{ghOrange}
\lane{2}{Pilot branch}{2}{4}{ghTeal}
\lane{3}{Other four branches}{4}{8}{ghTeal}
\lane{4}{Dallas HQ}{8}{11}{ghTeal}
\lane{5}{Last MPLS circuits cancelled}{11}{12}{ghGrayLine}
\end{tikzpicture}

\vspace{0.2em}
\scriptsize
\renewcommand{\arraystretch}{1.0}
\begin{tabular}{@{}>{\raggedright\arraybackslash}p{0.28\textwidth}>{\raggedright\arraybackslash}p{0.62\textwidth}@{}}
\textbf{Risk} & \textbf{Mitigation}\\ \midrule
Circuit lead times (London, New York) & Order in month 1; MPLS stays until each new circuit is live\\
Closet power for UPOE switches & Power and UPS checked in the site surveys\\
802.1X locking people out & Pilot group, permissive fallback, then enforcement\\
A team of four running a migration & SHI staging, zero-touch setup, deployment support\\
\end{tabular}
\end{frame}
\note{
\cue Remote access goes early because it fixes the manual failover and doesn't depend on circuits.
\cue Pilot: a smaller US branch with the best circuit options. HQ last; it benefits from lessons learned.
\cue Each office keeps MPLS 30--60 days after cutover, then it's cancelled.
\cue These are estimates: circuit quotes set the real dates.
}

% =====================================================================
% 11b. Business case for leadership
% =====================================================================
\begin{frame}{What leadership gets for the spend}
\eyebrow{Business case \textperiodcentered{} built into the quote}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.315\textwidth}
\begin{block}{Costs that go away}
\begin{tightitems}
\item MPLS, from each office's cutover (no penalty)
\item Four wireless controllers
\item VPN concentrators in both DCs
\item Backhaul and inspection load in the DCs
\item NPS servers, later
\end{tightitems}
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{What it costs}
\begin{tightitems}
\item Hardware for six offices and two hubs
\item One 60-month subscription, one end date
\item Secure Access, per user
\item Two 1~Gbps circuits per site
\item SHI deployment services
\end{tightitems}
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{What it buys}
\begin{tightitems}
\item No end-of-life gear left
\item Failover without an email
\item Security at every office
\item One dashboard a team of four can run
\end{tightitems}
\end{block}
\end{column}
\end{columns}
\medskip
\begin{tcolorbox}[colback=ghTealLight,colframe=ghTealLight,arc=3pt,left=8pt,right=8pt,top=3pt,bottom=3pt]
\footnotesize\color{ghNavy}{\bfseries The deliverable for leadership:} a five-year view comparing MPLS plus a like-for-like refresh with internet transport plus this design, built from your MPLS invoices and circuit quotes.
\end{tcolorbox}
\end{frame}
\note{
\cue The brief says the team must take quotes to senior leadership: this is the slide Dana takes upstairs.
\cue No prices today on purpose: ``I'd rather show you real numbers from your invoices than guess.''
\cue Month to month means no termination penalty, so every cutover shows savings that same month.
\cue Compare against a like-for-like refresh: that's the incumbent's quote, without naming them.
}

% =====================================================================
% 12. Summary
% =====================================================================
\begin{frame}{Summary: LAN, wireless and SASE}
\eyebrow{Summary}
\small
\renewcommand{\arraystretch}{1.25}
\begin{tabular}{@{}l >{\raggedright\arraybackslash}p{0.78\textwidth}@{}}
\toprule
\textbf{LAN} & Meraki-managed Catalyst switching at every office; switches route the LAN; 802.1X on every port with Intune certificates\\ \midrule
\textbf{Wireless} & Wi-Fi 7 sized for coverage; no controllers; three SSIDs, including one for older devices\\ \midrule
\textbf{SASE} & Local breakout through Cisco Secure Access; SD-WAN replaces MPLS one office at a time\\ \midrule
\textbf{Remote access} & Nearest cloud location, automatic failover, zero-trust access to apps\\ \bottomrule
\end{tabular}\par\medskip
{\footnotesize{\color{ghTeal}\bfseries Cisco portfolio:} Meraki dashboard for switching, Wi-Fi and SD-WAN; Secure Access; Intune and Entra ID integration.\quad
{\color{ghTeal}\bfseries SHI:} surveys, staging, migration support, lifecycle management.\par}
\end{frame}
\note{
\cue ``We're at the last 10 minutes, so let me summarize.''
\cue Name LAN, wireless and SASE out loud: that's what the brief asks for.
\cue Land the point: one dashboard, one identity source, so four people can run six offices, and nobody has to read a maintenance email again.
}

% =====================================================================
% 13. Assumptions
% =====================================================================
\begin{frame}{Six assumptions to confirm}
\eyebrow{Assumptions}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.315\textwidth}
\begin{block}{Circuits}
Two diverse 1~Gbps internet circuits at every site, matching the 1~Gbps in use today.
\end{block}
\begin{block}{Identity}
NPS stays at cutover; the Intune certificates used for Wi-Fi also work for wired 802.1X.
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{Scope}
Network only: servers, HCI clusters and endpoints stay as they are, on 25G switch ports.
\end{block}
\begin{block}{Compliance}
No client contract requires on-premises management or UK-only hosting.
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{Closets and cabling}
Cat6 or better to AP locations; closets have power and UPS for UPOE.
\end{block}
\begin{block}{Wi-Fi use}
Mostly wired means about 1 AP per 30 users is enough, confirmed by survey.
\end{block}
\end{column}
\end{columns}
\medskip
{\small Each one is a question for the design workshop; none blocks the next step.}
\end{frame}
\note{
\cue Naming assumptions shows judgment, not uncertainty.
\cue Discovery was light on these areas, so say so plainly: ``This is where we didn't get detail.''
\cue Ask: ``Any you can already tell me are wrong?''
}

% =====================================================================
% 14. Next steps
% =====================================================================
\begin{frame}{From this design to a pilot}
\eyebrow{Next steps}
\begin{columns}[T,onlytextwidth]
\begin{column}{0.315\textwidth}
\step{01}{Design workshop}{Confirm the six assumptions with your networking and security leads.}
\step{04}{Remote access pilot}{Secure Access for a pilot group of remote users.}
\end{column}
\begin{column}{0.315\textwidth}
\step{02}{Data collection}{Switch exports, floor plans, circuit inventory, MPLS costs.}
\step{05}{Budget and plan}{BOM, circuit quotes, MPLS-vs-internet cost view.}
\end{column}
\begin{column}{0.315\textwidth}
\step{03}{Site surveys}{RF, closet power and cabling at all six offices.}
\step{06}{Pilot branch}{Then the other branches, HQ last; MPLS cancelled per site.}
\end{column}
\end{columns}
\medskip
\begin{tcolorbox}[colback=ghTeal,colframe=ghTeal,coltext=ghPaper,arc=3pt,boxsep=2pt,left=8pt,right=8pt]
\small\textbf{Today's ask:} schedule the design workshop and share your MPLS invoices and circuit inventory so we can start quotes.
\end{tcolorbox}
\end{frame}
\note{
\cue Close by asking for a date for the workshop.
\cue If they hesitate: ``What would you need to see before committing to the workshop?'' Then stop talking.
\cue Thank them; promise a recap today.
}

% =====================================================================
% BACKUP -- show only if asked
% =====================================================================
\appendix

\begin{frame}[standout]
Backup\\[0.3em]{\normalsize\mdseries Sizing and circuits}
\end{frame}
\note{Only come here if asked ``what would this cost?'' or ``how did you size it?''}

% =====================================================================
% B1. Bill of materials
% =====================================================================
\begin{frame}{What gets replaced, and with what}
\eyebrow{Bill of materials \textperiodcentered{} estimates until surveys and exports}
\footnotesize
\setlength{\tabcolsep}{4pt}
\renewcommand{\arraystretch}{1.0}
\begin{tabular*}{\textwidth}{@{}l@{\extracolsep{\fill}}llr@{}}
\toprule
\textbf{Area} & \textbf{Today (est.)} & \textbf{Proposed} & \textbf{Today $\to$ proposed}\\ \midrule
Access & 3850 stacks & C9300-M stacks + one C9300X-48HX-M per floor for APs & 94 $\to$ 94\\ \midrule
Branch distribution & 3850 core stacks & C9300X-12Y-M pair per branch, routes the LAN & 10 $\to$ 10\\ \midrule
HQ core & 3850 core stack & C9300X-24Y-M pair, StackWise-1T & 2 $\to$ 2\\ \midrule
Wireless & Aironet 2700/3700 & CW9176I, sized for coverage & 116 $\to$ 98\\ \midrule
Controllers & WLCs in the DCs & Retired (cloud-managed) & 4 $\to$ 0\\ \midrule
Routing & ISRs on MPLS & SD-WAN pairs + vMX in Azure & 10 $\to$ 17\\ \midrule
\textbf{Total devices} & & & \textbf{236 $\to$ 221}\\ \bottomrule
\end{tabular*}\par\medskip
{\color{ghTeal}\bfseries Subscriptions:} Cisco Networking Subscription, 60 months: 106 switch, 98 AP and 17 SD-WAN licenses; Secure Access for 5,000 users.\par\smallskip
{\color{ghTeal}\bfseries Sizing:} 1.4 ports per user; about 1 AP per 30 users for coverage; 36 uplink modules (2 per stack); MX105 pairs at branches; C8455-G2-MX pairs at HQ and the hubs (10~Gbps VPN: room to grow past 1~Gbps links).
\end{frame}
\note{
\cue \textbf{Say first:} ``These are placeholders until we see your exports.''
\cue Switch count stays flat; AP count drops because most users are wired.
\cue HQ: 12 APs per floor; branches: 5 per floor. A survey sets the real number.
\cue Before quoting: confirm no part is end-of-sale, and whether HA spares need licenses.
}

% =====================================================================
% B2. Circuits
% =====================================================================
\begin{frame}{Two internet links per site replace MPLS}
\eyebrow{Circuits \textperiodcentered{} dedicated internet access}
\footnotesize
\setlength{\tabcolsep}{4pt}
\renewcommand{\arraystretch}{1.25}
\begin{tabular*}{\textwidth}{@{}l@{\extracolsep{\fill}}llrl@{}}
\toprule
\textbf{Site} & \textbf{Primary} & \textbf{Secondary} & \textbf{Size (est.)} & \textbf{Preferred hub}\\ \midrule
5 branches & DIA fiber, A & DIA or broadband, B & 1 Gbps $\times$ 2 & West: Phoenix; east: Dallas\\ \midrule
HQ Dallas & DIA fiber, A & DIA fiber, B & 1 Gbps $\times$ 2 & Dallas\\ \midrule
Both data centers & DIA fiber, A & DIA fiber, B & 1 Gbps $\times$ 2 each & Each backs up the other\\ \bottomrule
\end{tabular*}\par\medskip
\begin{columns}[T,onlytextwidth]
\begin{column}{0.315\textwidth}
\begin{block}{Diverse by design}
Different carriers and separate paths, so one fiber cut can't take a site down.
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{Both links active}
Traffic steers by measured performance; Secure Access tunnels run on both.
\end{block}
\end{column}
\begin{column}{0.315\textwidth}
\begin{block}{Order first}
Lead times set the schedule; month-to-month MPLS stays until each site is stable.
\end{block}
\end{column}
\end{columns}
\end{frame}
\note{
\cue Two 1~Gbps links everywhere matches what they run today, so no site loses capacity, and both links are active: 2~Gbps per site.
\cue Branches: two 1~Gbps links match what each office runs today, now with both links active.
\cue HQ and the hubs are the tightest: watch utilization in the dashboard and upgrade those first, e.g. a 10~Gbps port with a lower commit.
\cue Local breakout takes internet traffic off the hubs, so they carry only private traffic.
\cue Their MPLS invoices and usage replace these estimates.
}

\end{document}
