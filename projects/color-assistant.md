---
layout: "project"
order: 9
title: "Color Assistant — Color Identification for Accessibility"
label: "Undergraduate Project / 05"
category: "mobile"
summary: "Camera-based color identification app for accessibility."
technologies: [iOS, Swift, UIKit, AVFoundation, Grand Central Dispatch, Image Processing, Auto Layout]
# workflow: ["Camera input", "Color recognition", "Text and suggestions", "Spoken message"]
---
Voyager is a personal iOS project inspired by my passion for traveling and the limitations I encountered with existing travel planning platforms such as Tripadvisor and Expedia. I wanted to build a more flexible itinerary planner that brings trip organization, geographic exploration, and weather information into a single application.

## Motivation

As someone who enjoys planning detailed road trips and exploring new destinations, I often found myself switching between multiple applications to organize a single trip. Voyager is my attempt to consolidate that experience into a single, intuitive platform built around how I personally plan and experience travel.

## The Project

- Developed a custom camera interface using AVFoundation, featuring a live camera preview and crosshair overlay for precise color selection.
- Integrated RGB-based image processing to calculate average color values from a targeted region of a captured image.
- Implemented asynchronous camera session initialization using Grand Central Dispatch (GCD) to maintain UI responsiveness.
- Designed and implemented programmatic user interfaces using UIKit and Auto Layout to display sampled colors and their corresponding RGB values.
- Collaborated with a team to develop an accessibility-focused application informed by user personas and real-world use cases.

![People who worked on Color Assistant](../asset/colorassistant.jpg)

[Repository ↗](https://github.com/likhongomes/color_assistant)