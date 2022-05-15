# Welcome to the ProPresenter 7 Best Practices Wiki!
## Guidelines and rationale for church presentations

To keep corporate worship and sermon presentations running smoothly for Worship Leaders, Pastors, and Production teams, we’ve transitioned to using ProPresenter 7 with additional hardware across all Grace campuses. Here’s a [quick refresher guide](https://youtube.com/playlist?list=PLnrWM8g-DOcE40FTNAI7HPOl-NGR62sm_)!

# Preferences
## General

Slide logo lives in `/GoogleDrive/Shared drives/Production/Pro7 sync DO NOT DELETE/Pro7 logo.jpg`
The license number is from CCLI. Learn more about them here.

## Screens

Note that, when setting the screens up on a personal device, some displays may need to be configured as placeholders.

### Main projectors

Always verify the current output standard by reviewing the ATEM configuration settings. Though initially configured at 1080p29.97, we’ve upgraded our stream (due to improved internet reliability) to a 1080p59.94 standard at the time of this writing.

### Announcements

Always verify the current output standard by reviewing the ATEM configuration settings. Though initially configured at 1080p29.97, we’ve upgraded our stream (due to improved internet reliability) to a 1080p59.94 standard at the time of this writing.

### Stream

Always verify the current output standard by reviewing the ATEM configuration settings. Though initially configured at 1080p29.97, we’ve upgraded our stream (due to improved internet reliability) to a 1080p59.94 standard at the time of this writing.

### Stage Display

Always verify the current output standard by reviewing the ATEM configuration settings. Though initially configured at 1080p29.97, we’ve upgraded our stream (due to improved internet reliability) to a 1080p59.94 standard at the time of this writing.

### Mixer multiview

At Anderson presently, our “Mixer view” output runs directly to a Blackmagic Design SDI to HDMI converter behind the stream audio console, and is converted to 1080p60 for the multiview monitor above the stream audio console.

## Import

## Video Input

## Network

## Sync

## Services

## Audio

## Advanced

## Devices

## Audio MIDI Setup
Configure an IAC Driver for a MIDI device called “Bus 1”, making sure to check that the “Device is online”.

# Audience Looks
[How to use Audience Looks](https://docs.google.com/spreadsheets/d/1hTpEacHrv704EsxYSlQ3KK749mRV4w3aypfXXZ5COxA/edit?usp=sharing):
Three standard looks are provided to handle the common cases: "HOUSE+STREAM", "HOUSE ONLY", and "STREAM ONLY". Use them as often as possible to manage which layers are dispatched to which outputs. These looks do not modify the theme. 
Ministries that require different layer configurations or different themes should create looks and prepend them with a short, ministry-specific tag, as in "GBC Sermon - Verse" or "JCT No Slide". Note that themes in slides should not be frequently changed for ministry, as this will disrupt existing slides. 

## House + Stream

Use this look for slides that require full-screen display on the stream, such as images or preformatted text. Previously titled “Image”, as used for fullscreen images.
Picture-in-picture video display is sometimes preferable to allow the audience to see a speaker while the full-screen content is displayed. In these cases, consider "PiP UL" or another from the PiP family. 

## House only

Use this look to prevent anything and everything from being sent to the stream. Previously titled “Blank”.

## Stream only

Use this look to prevent anything and everything from being sent to the stream. Previously titled “Blank”.

## Worship

Presentation theme (Stream): Worship
Use this theme over subtle backgrounds for worship lyrics. Note that the Worship theme will cover a significant portion of the stream screen, so do not use this look over camera feeds.

## CCLI

Use this look for the first slide of a song only, where the CCLI has been added to the bottom right corner.

## Sermon - Key Point

## Sermon - Verse

## Sermon - Text

## Sermon - Quote