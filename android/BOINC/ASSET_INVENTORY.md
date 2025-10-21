# Asset Inventory - Social Compute Network Rebrand

## Overview
Complete catalog of all visual assets in the BOINC Android app requiring review and replacement for the Social Compute Network rebrand.

**Inventory Date**: October 21, 2025  
**Repository**: https://github.com/OPISGUY/social-compute-2  
**Project Location**: `/android/BOINC/`  
**Asset Base Path**: `./app/src/main/res/`

---

## 1. Launcher Icons (CRITICAL PRIORITY)

### 1.1 Mipmap Resources
Total mipmap resources found: **21 files**

#### Density Breakdown
| Density | Icon Files | Status | Action Required |
|---------|------------|--------|-----------------|
| **anydpi-v26** | ic_launcher.xml | 🔴 Replace | Adaptive icon definition |
| **hdpi** | 4 files | 🔴 Replace | 72x72 px icons |
| **mdpi** | 4 files | 🔴 Replace | 48x48 px icons |
| **xhdpi** | 4 files | 🔴 Replace | 96x96 px icons |
| **xxhdpi** | 4 files | 🔴 Replace | 144x144 px icons |
| **xxxhdpi** | 4 files | 🔴 Replace | 192x192 px icons |

#### Icon Files Per Density
Each density folder contains:
1. **ic_launcher.png** - Main launcher icon (CRITICAL)
2. **ic_boinc_white.png** - White notification icon
3. **ic_boinc_notice_white.png** - Notification with badge
4. **ic_boinc_paused_white.png** - Paused state notification

### 1.2 Adaptive Icon (API 26+)
**File**: `mipmap-anydpi-v26/ic_launcher.xml`

This XML file references:
- Foreground layer (needs new icon design)
- Background layer (needs new brand color)

**Action**: Create new adaptive icon with SCN branding

### 1.3 Icon Replacement Checklist
- [ ] Design new SCN launcher icon
  - Use brand colors: #1976D2 (Deep Blue) + #00BCD4 (Electric Cyan)
  - Theme: Social computing, networking, collaboration
  - Style: Modern, geometric, minimal
  
- [ ] Create all density variants
  - [ ] mdpi: 48x48 px
  - [ ] hdpi: 72x72 px
  - [ ] xhdpi: 96x96 px
  - [ ] xxhdpi: 144x144 px
  - [ ] xxxhdpi: 192x192 px
  
- [ ] Create adaptive icon components
  - [ ] Foreground layer (108x108 dp, safe zone 66dp)
  - [ ] Background layer (solid color or simple gradient)
  - [ ] Update ic_launcher.xml
  
- [ ] Create monochrome icon (API 33+)
  - [ ] For themed icon support
  
- [ ] Create notification icons
  - [ ] ic_scn_white.png (simple silhouette)
  - [ ] ic_scn_notice_white.png (with notification badge)
  - [ ] ic_scn_paused_white.png (paused state indicator)

---

## 2. Drawable Resources

### 2.1 Summary
Total drawable resources: **95 files**

### 2.2 Drawable Categories

#### 2.2.1 Priority 1: BOINC-Branded Assets
Files that explicitly reference "BOINC" or contain BOINC branding:

**Files requiring immediate replacement**:
- Any drawables with "boinc" in filename
- BOINC logo variations
- Branded splash screens
- About screen graphics

#### 2.2.2 Priority 2: UI Icons
Navigation, action, and status icons:

**Categories**:
- Navigation icons (bottom nav, drawer)
- Action icons (add, refresh, settings, etc.)
- Status icons (running, paused, error, success)
- Menu icons
- Tab icons

#### 2.2.3 Priority 3: Backgrounds and Shapes
Layout backgrounds, dividers, and shape resources:

**Categories**:
- Background drawables
- Shape definitions (rounded corners, etc.)
- Dividers
- Shadows and elevations
- Gradients

### 2.3 Drawable Replacement Strategy

#### Keep As-Is:
- Generic Material Design icons
- Shape definitions (unless color changes needed)
- Neutral backgrounds

#### Update Colors Only:
- Icons using theme colors
- Backgrounds using brand colors
- Tinted graphics

#### Complete Replacement:
- BOINC logos
- Branded graphics
- Custom illustrations
- Splash screens

---

## 3. Layout Files

### 3.1 Summary
Total layout files: **40 XML files**

### 3.2 Layout Categories

#### 3.2.1 Activity Layouts (~11 files)
One layout per activity, defines main screen structure.

**Review Checklist**:
- [ ] Remove hardcoded "BOINC" text
- [ ] Update color references to use theme
- [ ] Replace ImageView sources with new assets
- [ ] Verify Material Design 3 compatibility

#### 3.2.2 Fragment Layouts (~12 files)
Modular UI components.

**Review Checklist**:
- [ ] Same as activity layouts
- [ ] Ensure consistent styling
- [ ] Update navigation elements

#### 3.2.3 Dialog Layouts
Custom dialog designs.

**Review Checklist**:
- [ ] Update branding elements
- [ ] Consistent button styling
- [ ] Theme-appropriate colors

#### 3.2.4 Item Layouts
RecyclerView and ListView item templates.

**Review Checklist**:
- [ ] Update status indicators
- [ ] Consistent typography
- [ ] Proper spacing and alignment

#### 3.2.5 Widget/Component Layouts
Reusable UI components, app widgets.

**Review Checklist**:
- [ ] Update to Material Design 3
- [ ] Brand-appropriate styling
- [ ] Accessibility compliance

### 3.3 Layout Files Requiring Special Attention

**High Priority**:
- `activity_main.xml` - Main app screen
- `activity_splash.xml` - Splash/launch screen (if exists)
- `activity_about.xml` - About screen with branding
- `fragment_projects.xml` - Project list display
- `fragment_tasks.xml` - Task list display
- Navigation drawer layouts
- Bottom navigation layouts

---

## 4. String Resources

### 4.1 Location
**File**: `./app/src/main/res/values/strings.xml`

### 4.2 Statistics
- **Total strings**: 261
- **Strings containing "BOINC"**: 23
- **Replacement priority**: 🔴 **CRITICAL**

### 4.3 String Categories Requiring Updates

#### 4.3.1 App Identity (CRITICAL)
```xml
<string name="app_name">BOINC</string>
<!-- Replace with: "Social Compute Network" -->

<string name="app_name_short">BOINC</string>
<!-- Replace with: "SCN" -->
```

#### 4.3.2 About/Help Text
All strings in about screen, help documentation, and info dialogs mentioning BOINC.

#### 4.3.3 Notification Text
Notification titles and messages referring to BOINC.

#### 4.3.4 Error Messages
Error strings that mention "BOINC" for clarity.

#### 4.3.5 Dialog Text
Dialog messages, confirmations, and prompts.

### 4.4 String Replacement Strategy

**Find and Replace Rules**:
1. "BOINC" → "Social Compute Network"
2. "Boinc" → "Social Compute Network"  
3. "boinc" → "SCN" (in technical contexts)
4. "Berkeley" → Remove or rephrase (where appropriate)

**Manual Review Needed**:
- Technical documentation strings
- URLs and links
- Developer-facing strings
- Acronyms and abbreviations

---

## 5. Color Resources

### 5.1 Location
**File**: `./app/src/main/res/values/colors.xml` (verify existence)

### 5.2 Brand Color Implementation

#### 5.2.1 Primary Colors
```xml
<!-- Social Compute Network Brand Colors -->
<color name="scn_primary">#1976D2</color>           <!-- Deep Blue -->
<color name="scn_primary_dark">#0D47A1</color>      <!-- Navy Blue -->
<color name="scn_primary_light">#64B5F6</color>     <!-- Light Blue -->
```

#### 5.2.2 Secondary Colors
```xml
<color name="scn_secondary">#00BCD4</color>         <!-- Electric Cyan -->
<color name="scn_secondary_dark">#0097A7</color>    <!-- Deep Cyan -->
<color name="scn_secondary_light">#80DEEA</color>   <!-- Pale Cyan -->
```

#### 5.2.3 Accent Colors
```xml
<color name="scn_success">#4CAF50</color>           <!-- Success Green -->
<color name="scn_warning">#FF9800</color>           <!-- Warning Orange -->
<color name="scn_error">#F44336</color>             <!-- Error Red -->
<color name="scn_info">#9C27B0</color>              <!-- Info Purple -->
```

#### 5.2.4 Neutral Colors
```xml
<!-- Light Theme -->
<color name="scn_text_primary">#1A1A1A</color>
<color name="scn_text_secondary">#757575</color>
<color name="scn_background">#FFFFFF</color>
<color name="scn_surface">#FAFAFA</color>

<!-- Dark Theme -->
<color name="scn_text_primary_dark">#FFFFFF</color>
<color name="scn_text_secondary_dark">#BDBDBD</color>
<color name="scn_background_dark">#121212</color>
<color name="scn_surface_dark">#1E1E1E</color>
```

### 5.3 Color Replacement Tasks
- [ ] Create colors.xml with SCN palette
- [ ] Replace all BOINC color references
- [ ] Implement dark theme colors
- [ ] Test contrast ratios (accessibility)
- [ ] Update theme to use new colors

---

## 6. Theme/Style Resources

### 6.1 Location
**File**: `./app/src/main/res/values/themes.xml` or `styles.xml`

### 6.2 Material Design 3 Implementation

#### 6.2.1 Base Theme
```xml
<style name="Theme.SocialComputeNetwork" parent="Theme.Material3.DayNight">
    <item name="colorPrimary">@color/scn_primary</item>
    <item name="colorPrimaryVariant">@color/scn_primary_dark</item>
    <item name="colorOnPrimary">@color/white</item>
    
    <item name="colorSecondary">@color/scn_secondary</item>
    <item name="colorSecondaryVariant">@color/scn_secondary_dark</item>
    <item name="colorOnSecondary">@color/white</item>
    
    <item name="colorError">@color/scn_error</item>
    <item name="android:statusBarColor">@color/scn_primary_dark</item>
</style>
```

#### 6.2.2 Typography Styles
```xml
<!-- Display Styles -->
<style name="TextAppearance.SCN.DisplayLarge">
    <item name="android:textSize">57sp</item>
    <item name="android:fontFamily">sans-serif</item>
</style>

<!-- Headline Styles -->
<style name="TextAppearance.SCN.HeadlineMedium">
    <item name="android:textSize">28sp</item>
    <item name="android:fontFamily">sans-serif</item>
</style>

<!-- Body Styles -->
<style name="TextAppearance.SCN.BodyLarge">
    <item name="android:textSize">16sp</item>
    <item name="android:fontFamily">sans-serif</item>
</style>
```

### 6.3 Theme Tasks
- [ ] Create Material Design 3 base theme
- [ ] Implement light theme
- [ ] Implement dark theme
- [ ] Define text styles (Display, Headline, Title, Body, Label)
- [ ] Define component styles (Button, Card, Chip, etc.)
- [ ] Apply theme throughout app
- [ ] Test theme switching

---

## 7. Asset Creation Tools

### 7.1 Recommended Tools

#### For Vector Graphics (Icons)
- **Android Studio Vector Asset Studio** (built-in, free)
- **Figma** (excellent for collaboration, free tier available)
- **Adobe Illustrator** (professional, paid)
- **Inkscape** (open-source, free)

#### For Raster Graphics (Launcher Icons)
- **Android Studio Image Asset Studio** (recommended, built-in)
- **Figma** (can export to multiple densities)
- **Adobe Photoshop** (professional, paid)
- **GIMP** (open-source, free)

#### For Logo Design
- **Figma** (recommended for this project)
- **Adobe Illustrator**
- **Canva Pro**
- **Inkscape**

### 7.2 Asset Export Specifications

#### Launcher Icons
- **Format**: PNG-24 with transparency
- **Color space**: sRGB
- **Safe zone**: 80% of canvas (centered)
- **Densities**: mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi

#### Adaptive Icons
- **Foreground**: 108x108 dp canvas, 66dp safe zone
- **Background**: 108x108 dp, solid color or simple gradient
- **Format**: Vector drawable (XML) or PNG

#### Notification Icons
- **Format**: PNG-24 with transparency
- **Color**: White only (#FFFFFF)
- **Style**: Simple silhouette
- **Safe area**: 80% of canvas

#### UI Icons
- **Format**: Vector drawable (XML preferred)
- **Size**: 24x24 dp
- **Style**: Material Design icons or custom matching style

---

## 8. Asset Replacement Timeline

### Week 1: Critical Assets
- [ ] Design SCN logo concept
- [ ] Create launcher icons (all densities)
- [ ] Create adaptive icon
- [ ] Create notification icons
- [ ] Implement icons in app

**Estimated Time**: 12-16 hours

### Week 2-3: UI Assets
- [ ] Create navigation icons
- [ ] Create action icons
- [ ] Create status indicators
- [ ] Replace BOINC-branded drawables
- [ ] Update layout icon references

**Estimated Time**: 16-24 hours

### Week 3-4: Theme & Colors
- [ ] Implement color palette
- [ ] Create Material Design 3 theme
- [ ] Apply theme to all screens
- [ ] Test light/dark modes
- [ ] Accessibility testing

**Estimated Time**: 12-16 hours

### Week 4-5: Polish
- [ ] Review all visual elements
- [ ] Fix inconsistencies
- [ ] Final visual testing
- [ ] Device/screen size testing
- [ ] Performance optimization

**Estimated Time**: 8-12 hours

---

## 9. Asset Validation Checklist

### Before Replacing Assets
- [ ] Design matches brand guidelines
- [ ] All required densities/formats created
- [ ] Files named correctly
- [ ] Proper dimensions and specifications
- [ ] Optimized file sizes

### After Replacing Assets
- [ ] Asset displays correctly in app
- [ ] Works in light and dark modes
- [ ] Displays on various screen sizes
- [ ] No broken image references
- [ ] Meets accessibility standards
- [ ] Performance not impacted

### Visual Quality Checks
- [ ] Icons are crisp and clear
- [ ] Colors are accurate
- [ ] Contrast ratios meet standards (4.5:1 minimum)
- [ ] Animations smooth (if any)
- [ ] Consistent visual style

---

## 10. Priority Matrix

### Critical (Do First - Week 1)
1. 🔴 Launcher icons (21 files)
2. 🔴 App name strings (23 occurrences)
3. 🔴 Notification icons

### High (Week 2-3)
4. 🟠 Navigation icons
5. 🟠 Action icons
6. 🟠 Color palette implementation
7. 🟠 Theme updates

### Medium (Week 3-4)
8. 🟡 Drawable resource review
9. 🟡 Layout file updates
10. 🟡 Typography system
11. 🟡 Dark mode optimization

### Low (Week 4-5)
12. 🟢 Illustration updates
13. 🟢 Splash screen enhancement
14. 🟢 Widget styling
15. 🟢 Animation refinements

---

## 11. Files Requiring Manual Review

### Layouts with Likely Branding
- `activity_main.xml`
- `activity_splash.xml` (if exists)
- `activity_about.xml`
- `fragment_preferences.xml`
- Navigation drawer header

### Drawables with Likely Branding
- Any file with "boinc" in name
- Logo files
- Splash screen graphics
- About screen images

### Strings with Complex Context
- Help/documentation strings
- Legal text
- Attribution text
- Technical explanations

---

## 12. Success Criteria

### Asset Replacement Complete When:
- [ ] Zero BOINC visual branding visible
- [ ] All launcher icons show SCN branding
- [ ] Notifications use SCN icons
- [ ] Brand colors applied consistently
- [ ] Material Design 3 implemented
- [ ] Light and dark themes functional
- [ ] All layouts visually consistent
- [ ] Accessibility standards met
- [ ] No broken image references
- [ ] Performance unchanged or improved

---

## 13. Next Steps

### Immediate (This Week)
1. Review this inventory
2. Open project in Android Studio
3. Verify build succeeds
4. Begin logo design

### Phase 1 (Week 1-2)
1. Design and create launcher icon
2. Replace string resources
3. Implement new launcher icon
4. Test on device/emulator

### Phase 2 (Week 2-4)
1. Create complete icon set
2. Implement color palette
3. Apply Material Design 3 theme
4. Update all layouts

---

**Inventory Complete!** 📊

Total assets to address:
- **21** launcher icon files (critical)
- **95** drawable resources (review required)
- **40** layout files (review required)
- **23** strings with "BOINC" (replace all)
- **1** color palette (implement new)
- **1** theme system (update to Material Design 3)

**Next Action**: Open in Android Studio and begin Phase 1 implementation.
