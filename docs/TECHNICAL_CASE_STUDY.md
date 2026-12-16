# Technical Case Study

## Context

Ghost Detector is a horror toy for people who enjoy a scare with friends.

## Goal

A convincing, clearly simulated experience.

## Approach

An MVVM Flutter app combining camera effects, audio and bundled content.

## Key decisions

- **Atmosphere without false claims.** ghosts and events are scripted effects and presented as entertainment; only the magnetic-field number is read from the device.
- **Content that works offline.** stories, rituals, sounds and words are bundled as static catalogues.
- **Layering effects over the camera.** camera preview, motion sensors and animated assets are combined in the hunt screens.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | provider |
| Device | camera, sensors_plus, just_audio, video_player, record |
| Services | Firebase, ad mediation |
