# Project Context

This is a mobile webapp port of a Unity board game assistant.

## Reference Materials
- See docs/unity-reference.md for original patterns
- Target: Single HTML file, vanilla JS, mobile-only
- Constraint: Maximum 400 lines total

## Key Conversions
- Unity JsonUtility → JSON.stringify/parse
- Unity persistentDataPath → localStorage
- Unity Random.Range(1, n+1) → Math.floor(Math.random() * n) + 1

## DO NOT
- Import Unity-specific patterns (MonoBehaviour, Coroutines, etc.)
- Use frameworks or libraries
- Create multi-file architecture in Phase 1