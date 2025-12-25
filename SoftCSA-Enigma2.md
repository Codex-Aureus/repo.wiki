# SoftCSA – Übersicht & Vorteile

## Überblick

SoftCSA erweitert Enigma2 um eine native Software-Entschlüsselung für Kanäle mit  
CSA-ALT (Algorithmus 3).

Diese Kanäle können von der Hardware-Descrambling-Einheit vieler Receiver nicht verarbeitet werden und mussten bisher über OSCam StreamRelay entschlüsselt werden.

SoftCSA integriert die Entschlüsselung direkt in den Enigma2-Prozess. Der verschlüsselte Transport-Stream wird empfangen, in Software entschlüsselt und anschließend wie ein normaler Sender an den AV-Decoder weitergereicht.

Ergebnis: schnelleres Umschalten, bessere Performance und volle Feature-Unterstützung.

---

## Vorteile gegenüber StreamRelay

| Funktion | StreamRelay | SoftCSA |
|--------|-------------|---------|
| Kanalumschaltung | Verzögert (HTTP-Overhead) | Schnell (direkt) |
| Timeshift | Eingeschränkt | Voll funktionsfähig |
| Aufnahmen | Umständlich | Wie bei normalen Sendern |
| Mehrfach-Tuner | Zusätzliche Last | Kein Overhead |
| Tonspurwahl | Teilweise problematisch | Funktioniert normal |
| EPG / Untertitel | Teilweise fehlerhaft | Vollständig |
| FCC (Fast Channel Change) | Nicht möglich | Unterstützt |

---

## Technische Highlights

- Transparente Integration – SoftCSA-Kanäle verhalten sich wie normale Sender
- Automatische Aktivierung – Enigma2 aktiviert SoftCSA bei Bedarf
- Hardware-Decoder bleibt aktiv – nur die Entschlüsselung erfolgt in Software
- Plattformübergreifend getestet (Broadcom, HiSilicon, AMLogic)
- SoftCSA-Status in den Systeminformationen sichtbar
- Optionaler SoftCSA-Indikator in Skins möglich

---

## FAQ

### Was ist SoftCSA genau?

SoftCSA ist eine Software-Descrambling-Implementierung direkt in Enigma2.  
Bei CSA-ALT-verschlüsselten Sendern übernimmt Enigma2 selbst die Entschlüsselung, ohne den Umweg über OSCam StreamRelay.

---

### Warum ist SoftCSA sinnvoll?

- Kein StreamRelay-Overhead
- Direktes Descrambling im Enigma2-Prozess
- Deutlich bessere Umschaltzeiten
- Stabile Wiedergabe
- Volle Aufnahme- und Timeshift-Funktion
- FCC-Unterstützung

---

## Voraussetzungen

### Unterstützte Receiver

Die Box muss SoftCSA unterstützen (siehe BuildStatus-Liste im Image).

### Image

- OpenATV 7.6  
- Build ab 15.12.2025  
- Devel-Feed aktiviert mit:

    `wget -O - -q https://feeds2.mynonpublic.com/devel-feed | bash`

---

## OSCam

Aktueller OSCam-Master mit Extended-CW-Support:

    opkg install oscam-master

Benötigte Library (wird in der Regel automatisch mitinstalliert):

    opkg install libdvbcsa1

---

## Einrichtung

### 1. StreamRelay deaktivieren

- Sender markieren → „Sender ohne StreamRelay abspielen“
- Oder Datei /etc/enigma2/whitelist_streamrelay umbenennen oder löschen

---

### 2. OSCam konfigurieren

In der oscam.conf im Abschnitt [dvbapi]:

    pmt_mode = 6
    extended_cw_api = 1

Alternativ über das OSCam-WebIF:  
Config → DVBApi

---

### 3. Funktion prüfen

Im OSCam-Log sollte folgender Eintrag erscheinen:

    Client connected: 'Enigma2' (protocol version = 3)

protocol version = 3 bestätigt die Extended-CW-Verbindung.

---

## Erkennung von SoftCSA

- Systeminformationen: Menü → Informationen → Systeminformationen
- OSCam-Log: Software-Entschlüsselung wird protokolliert
- Optionaler SoftCSA-Indikator in der Infobar

---

## Aufnahmen & Timeshift

- Aufnahmen werden korrekt entschlüsselt gespeichert
- Timeshift funktioniert ohne Einschränkungen
- Aufnahmen sind am PC (z. B. VLC) abspielbar
- FCC (Fast Channel Change) wird unterstützt

---

## Unterstützte Chipsätze

- Broadcom: BCM7252S, BCM7278, BCM73625
- HiSilicon: Hi3798MV200
- AMLogic: DreamOne, DreamTwo

---

## Skin-Integration (optional)

    <widget alphatest="blend" pixmap="icons/ico_softcsa.png"
        position="1800,1004" size="56,35" render="Pixmap"
        source="session.CurrentService" zPosition="3">
        <convert type="ServiceInfo">IsSoftCSA</convert>
        <convert type="ConditionalShowHide"/>
    </widget>

Das Icon muss unter icons/ico_softcsa.png im Skin vorhanden sein.

---

## Hinweise & Einschränkungen

- Nur CSA-ALT (Algorithmus 3)
- OSCam weiterhin erforderlich (Key-Bereitstellung)
- Test-/Preview-Status – Feedback erwünscht
