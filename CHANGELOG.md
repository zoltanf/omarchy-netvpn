# Changelog

## 0.3.5 — 2026-11-26

- Disconnecting an AmneziaWG tunnel no longer hands a blocked profile to
  `awg-quick down`. A profile counts as connected when its file name matches
  a running tunnel, so a profile imported under the name of a tunnel started
  elsewhere showed as connected, and disconnecting ran its `PreDown` hook as
  root. A blocked profile (and a tunnel started outside the widget) is now
  taken down by interface name, which makes awg-quick use its own config in
  `/etc/amnezia/amneziawg`. If that config does not exist, the disconnect
  fails with awg-quick's error. The same applies when switching from such a
  tunnel to another profile.
- AmneziaWG profiles with a `SaveConfig` line are blocked from connecting:
  on disconnect it makes awg-quick write the running config, private key
  included, as root into the profile's folder. The row reads "Blocked:
  contains SaveConfig".

## 0.3.4 — 2026-11-08

- AmneziaWG profiles that contain control characters (NUL bytes and the like,
  anything other than tab, CR and LF) are blocked from connecting. awg-quick
  reads profiles with Bash, which drops NUL bytes, so `Post<NUL>Up = …` hid a
  root hook from the panel's hook check and awg-quick still ran it. The
  profile list checks each file's raw bytes before reading it as text, and the
  parser checks the text again. The row reads "Blocked: contains hidden
  control characters". UTF-8 comments and CRLF line ends are unaffected.
- AmneziaWG profile files whose name contains a newline or another control
  character are no longer listed: such a name could add forged lines to the
  profile listing.

## 0.3.3 — 2026-11-07

- The saved-network check now runs for every saved network and looks at the
  saved profile's own type, not at what the access point advertises. In 0.3.2
  a fake access point could label itself WPA3-Enterprise (Suite-B-192), skip
  the check and get an old untrusted profile reconnected.
- New networks that advertise Suite-B-192, dynamic WEP, LEAP or an unknown
  security type also open `nmtui` instead of the password field.
- The row shows "Checking…" while the profile is read. Closing the popup
  during the check cancels the connect.
- The check script is found even when the plugin's folder name has spaces.
- Not changed: NetworkManager's own autoconnect. An untrusted profile can
  still be joined by NetworkManager itself until you fix or forget it in
  `nmtui`. EAP-PWD and EAP-TLS profiles without a server name also open
  `nmtui` (stricter than needed, on purpose).

## 0.3.2 — 2026-11-07

- A saved enterprise (802.1X) network connects from the popup only when its
  profile pins the authentication server: a CA certificate (a file, a folder
  or the system store) and the server's name (domain or subject match).
  Otherwise `nmtui` opens on that profile. Profiles made by 0.3.0 and earlier,
  or by the stock popup, trust any server, so reconnecting them could still
  hand the login to a fake access point. The check is read-only `nmcli`
  (`bin/netvpn-eap-check`); if it cannot read the profile, nmtui opens.

## 0.3.1 — 2026-11-07

- New enterprise (802.1X) Wi-Fi networks are set up in `nmtui` (opened in a
  floating terminal) instead of the popup's identity and password fields. The
  popup created a PEAP/MSCHAPv2 profile with no CA certificate or server
  domain, so a fake access point could collect the login (inherited from the
  stock panel, omacom/omarchy#13922). Saved enterprise networks still connect
  from the popup.

## 0.3.0 — 2026-09-27

- With one VPN tool in use, its name moves into the section title
  ("VPN · NETWORKMANAGER"). The block's header drops the glyph and the name
  line and keeps only the state and the gear, and the folded summary drops the
  tool name too. With several tools, nothing changes.
- DNS moved above VPN and always opens folded. Unfolding it lasts until the
  popup closes; `collapsedSections` now only keeps `vpn`.
- "IP Address" in the details grid is now "Local IP".
- Details grid: **Via** beside the public IP (`Direct`, or the VPN tunnel's
  name), and on Wi-Fi a **Signal** / **Link Rate** row at the top. Both come from
  `omarchy-network-status`, which already reported them but the stock panel
  never showed them.
- New popup order: details, Wi-Fi networks, Wi-Fi band, VPN, DNS.
- The public IP moved from the VPN section into the details grid.
- The details grid is no longer foldable.
- The Wi-Fi list opens folded while Wi-Fi is connected and unfolded while it
  is not. It unfolds by itself if Wi-Fi drops while the popup is open. This
  fold is decided per open and no longer saved; `collapsedSections` keeps
  `vpn` and `dns` only.
- Every VPN row has its own on/off switch. The single master switch is gone:
  with several profiles it did nothing but ask you to pick one. Right click on
  the bar icon and the `v` key still do the tool's default connect.
- VPN rows keep a stable order. nmcli lists the active profile first, so a
  connect used to swap rows under the cursor, and the next Enter flipped a
  different profile. The keyboard cursor now also follows its row by key.
- Opening onto the VPN section puts the cursor on the first row.

## 0.2.0 — 2026-09-27

- Foldable popup sections: Details, VPN, DNS provider and Wi-Fi networks each
  get a header with a chevron. Folded, the header shows a one-line summary.
  Click a header or press `c` to fold or unfold. A folded section is a single
  keyboard stop, and Enter unfolds it.
- Folds persist in the new `collapsedSections` setting.
- The vertical keyboard walk is now one ordered list of stops
  (`NetVpn.stopOrder`) instead of per-section rules. It skips sections that
  are off screen or folded.
- The VPN block's title is now the tool's name; the section header says "VPN".

## 0.1.0 — 2026-09-27

First release.

- Omarchy's network widget (Omarchy 4.0.4) and omarchy-vpn (1.5.0) combined
  into one bar icon and popup.
- The bar icon gets a shield badge while a VPN tunnel is up, faint while one is
  connecting, and a tooltip naming both the link and the tunnel.
- The popup gets a VPN section below the connection stats (switch, public IP,
  tool details, tool chips, tool settings, connect list, gear to hide tools).
  The keyboard cursor walks through it like any other section.
- Right click on the icon connects or disconnects the VPN, and middle click
  refreshes both halves. New keys in the popup: `v`, `d`, `s`, `/`.
- VPN IPC methods on the `omarchy.network` target, with a `vpn` prefix.
- The popup body scrolls when it is taller than the screen.
- Replaces `omarchy.network` through `clonedFrom`, so the keybind, IPC, the QR
  code card and the speed test card reach it.
- NetworkManager WireGuard profiles no longer need `wireguard-tools`
  installed to be listed.
