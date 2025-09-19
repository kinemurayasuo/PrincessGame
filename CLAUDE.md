# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Unity 3D game project called "PrincessGame" using Unity version 6000.1.10f1 with Universal Render Pipeline (URP).

## Key Commands

### Unity Project Management
- Open project in Unity Editor: Launch Unity Hub and open "My project" folder
- Build project: Use Unity Editor's Build Settings (File > Build Settings)
- Run in Editor: Press Play button in Unity Editor or Ctrl+P

### Development Workflow
- Script compilation: Unity automatically compiles C# scripts when saved
- Test in Editor: Use Unity Test Framework via Window > General > Test Runner
- Check console for errors: Window > General > Console in Unity Editor

## Project Structure

The game follows Unity's standard project structure:
- **Assets/**: Contains all game assets, scripts, and resources
- **ProjectSettings/**: Unity project configuration files
- **Packages/**: Package dependencies managed through Unity Package Manager

Key packages in use:
- Universal Render Pipeline (com.unity.render-pipelines.universal)
- Input System (com.unity.inputsystem)
- AI Navigation (com.unity.ai.navigation)
- Visual Scripting (com.unity.visualscripting)
- Multiplayer Center (com.unity.multiplayer.center)

## Architecture Notes

The project uses Unity's component-based architecture. New gameplay scripts should be placed in Assets/Scripts/ (create if not exists). The main scene is located at Assets/Scenes/SampleScene.unity.

When creating new scripts:
- Inherit from MonoBehaviour for component scripts
- Use Unity's built-in Input System for player input
- Follow Unity's naming conventions (PascalCase for classes, camelCase for fields)

## Input System Configuration

The project uses Unity's new Input System with actions defined in Assets/InputSystem_Actions.inputactions. When adding new input controls, modify this asset through Unity's Input Actions editor.