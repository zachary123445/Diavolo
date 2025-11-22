# Design Guidelines: Tactical War Game

## Design Approach

**Strategy Game Interface Pattern** - Drawing inspiration from modern digital board games (Chess.com, Lichess) and turn-based strategy titles, prioritizing clarity, immediate visual feedback, and intuitive controls. This is a utility-focused game where gameplay comprehension and interaction clarity are paramount.

## Core Design Principles

- **Instant State Recognition**: Every game element's state must be immediately clear
- **Tactical Clarity**: Grid and units must be crisp and unambiguous
- **Progressive Disclosure**: Show relevant information contextually (deployment vs. battle phase)
- **Responsive Feedback**: Every action provides immediate visual confirmation

## Typography

**Font Stack**: 
- Primary: 'Inter' or 'Roboto' (clean, highly legible for UI)
- Accent: 'Space Mono' or 'JetBrains Mono' (for game stats, turn counter, currency display)

**Hierarchy**:
- Game title: Bold, 24px
- Phase indicators: Semibold, 18px
- Turn/status text: Medium, 14px
- Currency/stats: Mono font, 16px
- Grid coordinates (optional): 10px

## Layout System

**Spacing Primitives**: Consistent use of 4, 8, 16, 24, 32 units
- Grid tile size: 60px × 60px (larger than original for better clickability)
- Grid gap: 2px (thin borders for visual separation)
- Panel padding: 16px
- Section spacing: 24px

**Screen Structure**:
- Center-focused layout with game board as primary element
- Top bar: Game title, phase indicator, turn status (h-16)
- Side panel (300px width): Player stats, currency, game log
- Bottom: Action buttons (End Turn, Reset Game)
- All contained within max-w-7xl centered container

## Component Library

### Game Board
- 10×10 grid with equal-sized square tiles
- Tiles: Rounded corners (rounded-md), subtle shadow on hover
- Border: 4px solid frame around entire grid
- Background: Contrasting from page to create "board" appearance

### Unit Tiles
**States**:
- Empty: Neutral background, subtle border
- Player Unit: Distinct visual (icon or letter "P"), thick border
- AI Unit: Different visual (icon or letter "A"), thick border  
- Selected Unit: Pulsing border animation, elevated shadow
- Valid Move Target: Light highlight overlay with dashed border
- Attack Target: Red highlight overlay when hovering with unit selected

**Unit Representation**:
- Simple icons or bold letters (avoid complex graphics)
- HP indicator: Small badge in corner showing remaining health
- Clear ownership: Player units bottom-aligned, AI units top-aligned initially

### Control Panel
**Player Stats Card**:
- Currency remaining (large, prominent number)
- Units deployed / total
- Units alive in battle phase

**Game Log** (scrollable):
- Recent 5-8 actions shown
- Action types color-coded (deploy, move, attack, defeat)
- Auto-scroll to latest

### Buttons
- Primary action (End Turn): Large, full-width in panel, bold text
- Secondary actions (Reset, Help): Smaller, outline style
- All buttons: Rounded (rounded-lg), generous padding (px-6 py-3)

### Phase Indicators
- Deployment Phase: Badge with "Deployment" + remaining currency
- Battle Phase: Badge with current turn (Your Turn / AI Turn)
- Visual distinction via badge style and animation on turn change

## Interactions & Animations

**Minimal, Purposeful**:
- Tile selection: Instant border change + subtle scale (scale-105)
- Valid moves: Fade-in overlay (200ms)
- Unit movement: Slide animation (300ms) from origin to destination
- Attack result: Shake animation on defender, fade-out if defeated
- Turn change: Brief flash or pulse on turn indicator
- NO background animations or decorative motion

## Information Hierarchy

1. **Primary**: Game board (largest, central)
2. **Secondary**: Current phase/turn status (prominent top bar)
3. **Tertiary**: Stats and currency (side panel)
4. **Supporting**: Action log (scrollable, lower priority)

## Responsive Considerations

- Desktop (primary): Side-by-side board + panel layout
- Tablet: Stack panel below board
- Mobile: Full-width board, collapsible stats panel
- Minimum board size: 320px (32px tiles on mobile)

## Images

**No hero image required** - This is a game interface where the playable grid is the hero element.

**Optional decorative elements**:
- Subtle background pattern (blueprint grid or tactical map texture) at very low opacity
- Small themed icons for game log events (sword for attack, shield for defend)

## Visual Tone

Clean, focused, tactical - like a digital war room interface. Avoid playful or cartoonish elements. Think strategy game meets modern dashboard: professional, clear, immediate.