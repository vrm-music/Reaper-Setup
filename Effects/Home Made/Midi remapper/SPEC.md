# MIDI Drum Keymap Mapper - Specification

## Project Overview
- **Name**: MIDI Drum Keymap Mapper
- **Type**: JSFX Plugin (REAPER)
- **Core Functionality**: Convert MIDI from one drum library to another using keymap files with intelligent articulation fallback
- **Target Users**: Music producers using multiple drum libraries

## Keymap File Format
Text file format (one articulation per line):
```
midi_note, midi_channel, category, name
```

Example:
```
36,10,Kick,Kick
37,10,Kick,Kick L
38,10,Kick,Kick R
38,10,Snare,Snare
40,10,Snare,Snare Rim
42,10,Hi-Hat,Hi-Hat Closed
44,10,Hi-Hat,Hi-Hat Open
```

Lines starting with `;` are comments.

## Category Hierarchy System
Categories grouped with fallback order:
- **Kick**: Kick L, Kick R -> Kick -> (any kick category)
- **Snare**: Snare Rim, Snare Ghost, Snare Cross, Snare X-Stick -> Snare -> (any snare category)
- **Hi-Hat**: All hi-hat variations -> Hi-Hat Closed -> Hi-Hat Open -> Hi-Hat Pedal
- **Tom**: All tom variations -> Floor Tom -> Mid Tom -> Hi Tom
- **Cymbal**: Chokes -> Crashes -> Rides -> Splashes -> China

## Articulation Mapping Logic
1. **Exact Match**: If input articulation name exists in output, map directly
2. **Sub-category Fallback**: If exact match fails, check sub-variations (e.g., "Kick L" falls back to "Kick")
3. **Category Fallback**: If sub-category fails, map to parent category
4. **First Available**: If all else fails, map to first available note in category
5. **Pass Through**: All articulations are preserved - never dropped

## UI Design

### Initial State (Both keymaps empty)
- Split view: Input (left) / Output (right)
- Each side has "Load Keymap" button
- Status text showing loaded file or "No keymap loaded"
- "Remap Now" button disabled until both loaded

### Remap State (After clicking Remap Now)
- Left panel: List of all input articulations (read-only)
- Right panel: Dropdown for each input articulation showing auto-mapped output
- "Back" button to return to initial state
- "Save Preset" and "Load Preset" buttons

### Minimal UI Layout (420x320)
- Dark theme: Background #262A30, Text #999EA6
- Accent color: #E6D934 (yellow)
- Font: Arial, 14pt bold for title, 11pt for body
- Button height: 25px
- Panel padding: 10px

## Preset Format
```json
{
  "version": 1,
  "inputKeymapName": "input_library",
  "outputKeymapName": "output_library",
  "mappings": [
    {
      "inputNote": 36,
      "inputCategory": "Kick",
      "inputArticulation": "Kick L",
      "outputNote": 36,
      "outputCategory": "Kick",
      "outputArticulation": "Kick"
    }
  ]
}
```

## MIDI Processing
- Zero latency direct routing
- Pass-through for CC messages
- Support note on/off velocity mapping
- Channel handling preserved

## Acceptance Criteria
1. Plugin loads without errors in REAPER
2. Can load valid JSON keymap files on both sides
3. Articulation mapping works with hierarchy fallback
4. All input articulations are preserved in output
5. Manual override dropdowns work correctly
6. Presets can be saved and loaded
7. UI is responsive and minimal
8. MIDI processing has zero added latency
