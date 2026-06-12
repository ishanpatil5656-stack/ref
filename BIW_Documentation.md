# SFD Configuration Manager - Documentation

## SAS Detection Architecture & Kick-off Workshop Tabs

**Version:** 1.0  
**Last Updated:** December 2025

---

## Table of Contents

1. [Introduction](#introduction)
2. [Quick Reference Guide](#quick-reference-guide)
   - [SDA Quick Start](#sda-quick-start)
   - [Kickoff Quick Start](#kickoff-quick-start)
   - [Common Workflows](#common-workflows-quick-ref)
   - [Keyboard Shortcuts](#keyboard-shortcuts-quick-ref)
   - [Troubleshooting Quick Fixes](#troubleshooting-quick-fixes)
3. [SAS Detection Architecture (SDA) Tab](#sas-detection-architecture-sda-tab)
   - [Getting Started](#getting-started)
   - [Loading JSON Configuration](#loading-json-configuration)
   - [Understanding the Interface](#understanding-the-interface)
   - [Working with Configuration Data](#working-with-configuration-data)
   - [Editing and Modifying Data](#editing-and-modifying-data)
   - [Navigating Nested Data](#navigating-nested-data)
   - [Change Tracking System](#change-tracking-system)
   - [Validation System](#validation-system)
   - [Export Functionality](#export-functionality)
   - [Notes Feature](#notes-feature)
4. [Kick-off Workshop Tab](#kick-off-workshop-tab)
   - [Overview](#overview)
   - [Workshop Configuration Setup](#workshop-configuration-setup)
   - [Workshop Structure](#workshop-structure)
   - [Managing Workshop Content](#managing-workshop-content)
   - [File Attachments](#file-attachments)
   - [Auto-Save Features](#auto-save-features)
   - [Exporting Workshop Documentation](#exporting-workshop-documentation)
5. [Advanced Features](#advanced-features)
6. [Troubleshooting](#troubleshooting)
7. [Best Practices](#best-practices)

---

## Introduction

The **SFD Configuration Manager** is a comprehensive web-based tool designed to help business analysts, implementation consultants, and technical teams manage SAS fraud detection configurations and conduct kick-off workshops. This application provides two main functionalities:

1. **SAS Detection Architecture (SDA)** - For viewing, editing, and exporting SAS fraud detection configurations
2. **Kick-off Workshop** - For planning, conducting, and documenting project kick-off sessions

---

## Quick Reference Guide

This section provides a condensed quick-start reference for both the SAS Detection Architecture (SDA) and Kick-off Workshop functionalities. For detailed explanations, refer to the full sections below.

### SDA Quick Start

#### Loading & Basic Operations

```
1. Select "SAS Detection Architecture" in system selector
2. Click "Load JSON Configuration" → Select your .json file
3. File loads → Tabs appear → Start editing
```

#### Key Actions Reference Table

| Action              | How To                                                    | Button State               |
| ------------------- | --------------------------------------------------------- | -------------------------- |
| **Edit Data**       | Click in table cells, modify values                       | Auto-saves                 |
| **Add New Item**    | Scroll to bottom → Click "Add Row" or "Add Object"        | Always available           |
| **Delete Item**     | Click "Delete" in Actions column → Confirm                | Always available           |
| **Undo Changes**    | Click "↶" (undo button) on modified row                   | Appears when modified      |
| **Restore Tab**     | Click "↶ Restore Changes In This Tab"                     | Enabled when changes exist |
| **Navigate Nested** | Click "📋 Open nested field" → Use breadcrumbs to go back | On expandable cells        |
| **Export JSON**     | Click "Download JSON"                                     | Enabled when changes exist |
| **Export PDF**      | Click "Download PDF"                                      | Always enabled             |
| **Export DOCX**     | Click "Download DOCX"                                     | Always enabled             |
| **Export Excel**    | Click "Download Excel"                                    | Always enabled             |
| **Take Notes**      | Scroll to bottom → Type in Notes editor                   | Auto-saves after 1s        |

#### Mandatory Field Indicators

- **Red border + Yellow background + !** = Empty mandatory field (MUST fill)
- **Green border + White background + ✓** = Filled mandatory field (OK)
- **Asterisk (\*) in column header** = Mandatory field

#### View Modes

- **Table View**: User-friendly editing interface (DEFAULT)
- **JSON View**: Advanced JSON editor (toggle in view controls)

#### Change Tracking Visual Indicators

- **Yellow row** = Modified
- **Green row** = Newly added
- **Undo button (↶)** = Appears on modified rows only

### Kickoff Quick Start

#### Initial Setup Steps

```
1. Select "Kickoff" in system selector
2. Click "⚙️ KICK-OFF SETUP" button
3. Fill in workshop configuration:
   - Metadata (project name, client, dates, location)
   - Introduction content (objectives, delivery, audience)
   - Number of days (1-3)
   - Sessions per day
   - Session details (title, times, objectives, topics)
   - Breaks
   - Participants
4. Click "Save Configuration"
5. Workshop structure generates automatically
```

#### During Workshop Actions

| Task                  | How To                                                           |
| --------------------- | ---------------------------------------------------------------- |
| **Add Session Notes** | Expand session → Type in "Session Summary Notes" editor          |
| **Add Topic Notes**   | Scroll to topic → Type in "Notes" editor                         |
| **Update Status**     | Click status dropdown → Select: Not Started / In Progress / Done |
| **Attach Files**      | Click "Attach File" below topic notes → Select files (max 5MB)   |
| **Download File**     | Click "⬇ Download" next to filename                              |
| **Delete File**       | Click "🗑 Delete" next to filename → Confirm                      |
| **Add Participants**  | Go to Participants tab → Click "Add Participant"                 |

#### Auto-Save Behavior

- **Notes**: Save after 2 seconds of inactivity
- **Status**: Save immediately on change
- **Files**: Save immediately after upload
- **Participants**: Save after 2 seconds of inactivity

**Indicator**: Green toast appears bottom-right: "✓ Kick-off data auto-saved at [time]"

#### Export Options Comparison

| Export Type          | What's Included                                    | Use Case                    |
| -------------------- | -------------------------------------------------- | --------------------------- |
| **Full PDF**         | Everything: Title, agenda, participants, all notes | Post-workshop documentation |
| **Full DOCX**        | Everything: Title, agenda, participants, all notes | Editable deliverables       |
| **Agenda Only DOCX** | Just the agenda tables                             | Pre-workshop distribution   |

#### Status Color Codes

- **Gray**: Not Started
- **Orange**: In Progress
- **Green**: Done

#### Rich Text Toolbar Buttons

- **B**: Bold
- **I**: Italic
- **U**: Underline
- **• List**: Bullet points
- **1. List**: Numbered list
- **Font Size**: 12px - 20px
- **Clear**: Remove formatting

### Common Workflows Quick Ref

#### SDA: Import → Edit → Export JSON

```
1. Load JSON file
2. Navigate to desired tab
3. Edit values in table
4. Verify mandatory fields filled (green indicators)
5. Click "Download JSON"
6. Test in target system
```

#### SDA: Import → Review → Export PDF

```
1. Load JSON file
2. Review data in each tab
3. Add notes for documentation
4. Click "Download PDF"
5. Share with stakeholders
```

#### Kickoff: Configure → Conduct → Document

```
1. Click "⚙️ KICK-OFF SETUP"
2. Fill in all configuration
3. Save configuration
4. During workshop:
   - Update status as topics complete
   - Add notes in real-time
   - Attach relevant files
5. After workshop:
   - Click "Export as PDF"
   - Share documentation
```

### Keyboard Shortcuts Quick Ref

#### Notes Editors (Both SDA and Kickoff)

| Shortcut           | Action    |
| ------------------ | --------- |
| `Ctrl+B` / `Cmd+B` | Bold      |
| `Ctrl+I` / `Cmd+I` | Italic    |
| `Ctrl+U` / `Cmd+U` | Underline |

### Troubleshooting Quick Fixes

| Problem                       | Quick Fix                                        |
| ----------------------------- | ------------------------------------------------ |
| Download JSON button disabled | Make any change to enable it                     |
| Notes disappeared             | Check if in incognito mode; enable local storage |
| Validation not showing        | Add at least one object to activate validation   |
| Can't edit nested data        | Click "📋 Open nested field" button              |
| File upload fails             | Check file size (max 5MB)                        |
| Export slow                   | Be patient; large files take 10-30 seconds       |
| Workshop config not saving    | Check browser local storage settings             |

### Data Storage Locations

#### SDA

- **Notes**: `tabNotes_[filename]`
- **Structure**: `{ "Rules": "<p>notes</p>", "Organizations": "<p>notes</p>", ... }`

#### Kickoff

- **Workshop Data**: `kickoff_data`
- **Configuration**: `workshop_config`
- **Structure**:
  ```json
  {
    "participants": [...],
    "sessions": {
      "day1_session1_para1": { "notes": "...", "status": "done" },
      "day1_session1_summary": { "summary": "..." }
    },
    "files": {
      "day1_session1_para1": [{ "name": "file.pdf", "data": "..." }]
    }
  }
  ```

### Best Practice Checklist

#### Before Starting

- ✅ Create backup of original file
- ✅ Use standard (non-private) browser
- ✅ Ensure stable internet connection (for library loading)

#### During Work

- ✅ Fill mandatory fields immediately after adding items
- ✅ Export JSON periodically (every 30-60 minutes)
- ✅ Use Notes feature to document changes
- ✅ Review changes before final export

#### Before Closing

- ✅ Export final JSON
- ✅ Export PDF/DOCX for documentation
- ✅ Verify all mandatory fields filled
- ✅ Check that notes are saved (auto-save indicator appeared)

### File Size Limits

- **JSON Import**: No limit (browser dependent, typically 100MB+)
- **File Attachments**: 5MB per file
- **Local Storage Total**: ~5-10MB per domain
- **Export File Sizes**:
  - JSON: Same as import
  - PDF: Typically 1-10MB
  - DOCX: Typically 500KB-5MB
  - Excel: Typically 1-20MB (depends on data complexity)

---

## SAS Detection Architecture (SDA) Tab

### Getting Started

The SAS Detection Architecture (SDA) tab allows you to work with complex JSON configuration files for SAS fraud detection systems. This includes managing rules, schemas, message configurations, organizations, projects, and more.

#### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari)
- SAS Detection Architecture JSON configuration file
- Basic understanding of JSON structure and SAS fraud detection concepts

### Loading JSON Configuration

#### Step 1: Access the SDA Tab

1. Open the application in your web browser
2. Click on the **"SAS Detection Architecture"** option in the system selector at the top of the page
3. The interface will display an empty state with a file upload button

#### Step 2: Load Your Configuration File

1. Click the **"Load JSON Configuration"** button or drag and drop your JSON file onto the page
2. Select your SAS Detection Architecture JSON configuration file (must have `.json` extension)
3. The system will:
   - Parse the JSON file
   - Validate the structure
   - Clean up Publishing Destination fields (convert empty strings to `null`)
   - Normalize relation fields from strings to proper array format
   - Apply text shortening to rule data for better PDF formatting
   - Ensure all required tabs exist with default structure

#### Step 3: Verify File Loading

Once loaded, you'll see:

- **File Information Panel** displaying:
  - Filename
  - Load timestamp
  - Action buttons (Download JSON, Download PDF, Download DOCX, Download Excel)
- **Tab Navigation** showing all configuration sections
- **Content Area** displaying the selected tab's data

### Understanding the Interface

The SDA interface consists of several key components:

#### 1. **Header Section**

- **System Selector**: Toggle between Kick-off and SDA modes
- **File Upload Button**: Load new configuration files

#### 2. **File Information Panel**

- **Filename Display**: Shows the currently loaded file
- **Load Time**: Timestamp of when the file was loaded
- **Export Buttons**:
  - **Download JSON**: Export modified configuration (enabled when changes exist)
  - **Download PDF**: Generate formatted PDF report (always enabled)
  - **Download DOCX**: Generate Word document (always enabled)
  - **Download Excel**: Generate Excel spreadsheet with flattened data (always enabled)

#### 3. **Tab Navigation**

The system automatically creates tabs for each major configuration section:

- **Rules**: Fraud detection rules
- **Reusable Message Schemas**: Reusable message structures
- **Composite Message Schemas**: Composite message structures
- **Message Classification**: Message categorization
- **Lists**: Reference lists
- **Organizations**: Organizational structures
- **Projects**: Project configurations
- **Profile Variable Sets**: Variable set definitions
- **Alert Types**: Alert type configurations
- **MCT (Multi-Channel Transaction)**: Transaction configurations

#### 4. **Tab Content Area**

Each tab displays:

- **Tab Description**: Contextual information about the configuration section (expandable)
- **Sub-Tab Navigation**: Breadcrumb navigation for nested data
- **View Toggle**: Switch between Table and JSON views
- **Restore Button**: Undo all changes in the current tab
- **Data Table/Editor**: Main content area

#### 5. **Notes Section**

- **Rich Text Editor**: Take formatted notes specific to each tab
- **Auto-Save**: Automatic saving every second of inactivity
- **Persistence**: Notes are saved per file and per tab in browser local storage

### Working with Configuration Data

#### Data Organization

The SDA system organizes data in a hierarchical structure:

```
Main Tabs
├── Configuration Section (e.g., Rules, Schemas)
    ├── Objects (e.g., Rule 1, Rule 2)
        ├── Properties (e.g., name, description)
        └── Nested Fields (e.g., variables, conditions)
            └── Sub-Objects/Arrays
```

#### Tab Types and Their Purpose

##### **Rules Tab**

- **Purpose**: Manage fraud detection rules
- **Structure**: Object-based with auto-numbered display names (Rule 1, Rule 2, etc.)
- **Key Fields**:
  - `name`: Rule identifier (mandatory)
  - `description`: Rule description
  - `enabled`: Rule status
  - `publishingDestination`: Destination for rule publishing

##### **Reusable Message Schemas Tab**

- **Purpose**: Define reusable message structures
- **Structure**: Complex nested objects with variable sets
- **Key Features**:
  - Variable sets with arrays of variables
  - Hierarchical message structure definitions
  - Deep cloning for complex structures

##### **Composite Message Schemas Tab**

- **Purpose**: Combine multiple schemas into composite structures
- **Structure**: Object-based with schema references
- **Key Fields**: Schema relations and composite definitions

##### **Lists Tab**

- **Purpose**: Manage reference lists for fraud detection
- **Structure**: Array-based list definitions
- **Common Uses**: Country codes, currency codes, merchant categories

##### **Organizations Tab**

- **Purpose**: Define organizational hierarchies
- **Structure**: Nested objects with role relations
- **Key Fields**: Organization hierarchy, user relations, role assignments

##### **Projects Tab**

- **Purpose**: Project configuration management
- **Structure**: Object-based project definitions
- **Key Fields**: Project metadata, configurations, relationships

### Editing and Modifying Data

#### Table View Editing

The **Table View** provides an intuitive interface for editing configuration data:

##### **Basic Editing**

1. **Text Fields**: Click on any input field to edit the value
2. **Auto-Save**: Changes are tracked automatically as you type
3. **Type Conversion**: The system automatically converts values to proper types:
   - Numbers: Converted from strings to numeric values
   - Booleans: "true"/"false" strings converted to boolean
   - Null values: "null" strings converted to actual null
   - Publishing Destinations: Empty values default to `null`

##### **Property Names**

- Object property names are displayed in a user-friendly format:
  - Rules: "Rule 1", "Rule 2", etc.
  - Organizations: "Organization 1", "Organization 2", etc.
  - Schemas: "Schema 1", "Schema 2", etc.
- **Renaming**: Change the display name in the "Property Name" column
  - For Rules: Changing "Rule 1" to "Rule 5" updates the internal key to `rule_5`
  - The system prevents duplicate names

##### **Mandatory Fields**

Mandatory fields are marked with an asterisk (\*) in the column header:

- **Visual Indicators**:
  - Red border and yellow background when empty
  - Green border and white background when filled
  - Validation icon (! or ✓) next to the field
- **Mandatory Field List**:
  - Rules: `name`, `enabled`
  - Organizations: `name`, `organizationId`
  - Projects: `name`, `projectId`

##### **Publishing Destination Fields**

Special handling for publishing destination fields:

- Empty values are automatically set to `null`
- Display shows "null" text when value is null
- Can be changed to any other value as needed

#### JSON View Editing

Switch to **JSON View** for advanced editing:

1. Click the **"JSON"** toggle in the view controls
2. Edit the JSON directly in the text editor
3. Changes are validated in real-time
4. Invalid JSON will prevent saving and show an error

**Note**: JSON view is best for bulk edits or complex structural changes

#### Adding New Items

##### **Add Row (Arrays)**

1. Scroll to the bottom of the array table
2. Click **"Add Row"** button
3. The system creates a new row with:
   - Empty fields for simple data types
   - Default structure based on existing rows
   - Consistent schema for complex nested data (e.g., variables in Variable Sets)

##### **Add Object (Objects)**

1. Scroll to the bottom of the object table
2. Click **"Add Object"** button
3. The system automatically generates a unique object name:
   - Rules: `rule_1`, `rule_2`, etc.
   - Organizations: `org_1`, `org_2`, etc.
   - Schemas: `schema_1`, `schema_2`, etc.
4. For complex structures, the system creates a deep clone of existing objects with default values

#### Deleting Items

##### **Delete Button**

1. Locate the row you want to delete
2. Click the **"Delete"** button in the Actions column
3. Confirm the deletion in the popup dialog
4. The item is marked as deleted and tracked in change history

##### **Delete Object Property**

For object-based tabs:

1. Click **"Delete"** next to the object property name
2. Confirm the deletion
3. The property is removed and change is tracked

#### Undo Changes

##### **Row-Level Undo**

- Modified rows display an **"Undo" (↶)** button
- Click the undo button to revert all changes in that row
- The row returns to its original values from the loaded file

##### **Tab-Level Restore**

1. Click the **"Restore Changes In This Tab"** button in the view controls
2. Confirm you want to restore all changes
3. All modifications in the current tab are reverted to original values
4. New items added to the tab are removed
5. Deleted items are restored

**Visual Indicators**:

- The restore button is **disabled** (gray) when no changes exist
- The restore button is **enabled** (blue) when changes are present

### Navigating Nested Data

#### Understanding Nested Structures

Many configuration sections contain nested data:

- **Objects within Objects**: Organization hierarchies, project configurations
- **Arrays within Objects**: Variable sets, rule conditions
- **Complex Nested Arrays**: Variables in Variable Sets

#### Breadcrumb Navigation

The **breadcrumb navigation** shows your current location:

```
Reusable Message Schemas > Schema 1 > variableSets > variables
```

1. Click any breadcrumb to navigate back to that level
2. The view updates to show the selected level's data
3. Changes are preserved across navigation

#### Expandable Cells

Nested data is displayed with **expandable cells**:

##### **Simple Nested Fields**

- Show a summary: `{3 properties}` or `[5 items]`
- Click **"📋 Open nested field"** to navigate into the nested structure

##### **Complex Nested Fields**

For fields that are always displayed as nested (e.g., `variableRelation`, `variables`):

- Displayed with expandable interface regardless of complexity
- Summary shows item count
- Opens in a new sub-tab level for editing

#### Navigation Example

**Editing Variables in a Reusable Message Schema**:

1. Select **"Reusable Message Schemas"** tab
2. Click on a schema row's **"variableSets"** expandable cell
3. Click **"📋 Open nested field"**
4. Select the variable set to edit
5. Click **"📋 Open nested field"** on the `variables` field
6. Edit individual variables in the array table
7. Use breadcrumbs to navigate back to previous levels

### Change Tracking System

#### How Change Tracking Works

The SDA system maintains a comprehensive change tracking system:

1. **Original Data Snapshot**: Saved when file is loaded
2. **Current Data**: Updated as you make changes
3. **Change Tracker**: Records all modifications with:
   - Path to the changed field
   - Original value
   - Current value
   - Change timestamp

#### Visual Change Indicators

##### **Row Highlighting**

- **Yellow Background**: Row has been modified
- **Light Green Background**: Row is newly added
- **Normal Background**: Row is unchanged

##### **Undo Buttons**

- Appear next to modified rows (not on new rows)
- Click to revert the specific row's changes
- Disappear when changes are undone

##### **Button States**

- **Download JSON**: Only enabled when changes exist
- **Restore Tab**: Only enabled when the tab has changes
- Button color changes from gray (disabled) to blue (enabled)

#### Tracked Changes Include

1. **Field Value Changes**: Any modification to field values
2. **New Items**: Objects or array items added
3. **Deleted Items**: Objects or array items removed (marked for deletion)
4. **Nested Changes**: Changes in deeply nested structures

#### Viewing Change Summary

Currently, the change summary is tracked internally. Future versions may include:

- Change log viewer
- Change diff comparison
- Change export functionality

### Validation System

#### Mandatory Field Validation

The validation system ensures data integrity:

##### **Real-Time Validation**

- Validates as you type
- Updates validation indicators immediately
- Shows error count in validation summary

##### **Validation Summary** (Top of page, if implemented)

- **Total Errors**: Count of mandatory fields that are empty
- **Tabs with Errors**: List of tabs containing validation errors
- **Quick Navigation**: Click on a tab in the summary to navigate directly

##### **Per-Field Validation**

- **Empty Mandatory Field**:
  - Red border
  - Yellow background
  - Red "!" indicator
- **Filled Mandatory Field**:
  - Green border
  - White background
  - Green "✓" indicator

##### **Validation Error States**

```
🔴 Empty: User must fill this field
🟢 Valid: Field has a value
```

#### Default Tab Schemas

The system ensures consistency with default schemas for each tab:

**Rules Tab Defaults**:

- `name`: "" (mandatory)
- `description`: ""
- `enabled`: false (mandatory)
- `publishingDestination`: null

**Organizations Tab Defaults**:

- `name`: "" (mandatory)
- `organizationId`: "" (mandatory)
- `roleRelations`: []

**Variable Sets Defaults** (Complex):

- Uses deep cloning for structure consistency
- Ensures variables arrays have consistent schemas across all sets

### Export Functionality

#### Export Formats

The SDA system supports four export formats:

##### **1. JSON Export (Modified Configuration)**

- **Purpose**: Save your changes back to JSON format
- **Button State**: Enabled only when changes exist
- **Content**:
  - All modifications included
  - New items included
  - Deleted items removed
  - Preserves exact JSON structure
- **Filename**: `[original-filename]`
- **Use Case**: Save configuration for deployment or further editing

##### **2. PDF Export (Configuration Report)**

- **Purpose**: Generate a formatted PDF report of the configuration
- **Button State**: Always enabled
- **Content**:
  - Professional title page with SAS branding
  - Table of contents
  - Configuration sections organized by tab
  - Formatted tables with color coding
  - Page numbers and footers
  - SAS blue color scheme (RGB: 0, 109, 207)
- **Filename**: `[original-filename]_SDA_Report.pdf`
- **Features**:
  - Landscape orientation for wide tables
  - Automatic page breaks
  - Color-coded headers
  - Professional formatting
  - Shortened text for rules (auto-applied)
- **Use Case**: Documentation, stakeholder presentations, implementation guides

##### **3. DOCX Export (Configuration Document)**

- **Purpose**: Generate an editable Word document
- **Button State**: Always enabled
- **Content**:
  - Professional title page matching PDF format
  - Formatted tables with SAS styling
  - Editable content for further customization
  - Nested data presented in separate sections
- **Filename**: `[original-filename]_SDA_Report.docx`
- **Features**:
  - Uses Calibri font (default professional font)
  - SAS blue color scheme for headers
  - Table formatting with borders
  - Automatic heading styles
- **Use Case**: Editable documentation, client deliverables, internal review

##### **4. Excel Export (Flattened Data)**

- **Purpose**: Export configuration data in spreadsheet format
- **Button State**: Always enabled
- **Content**:
  - Completely flattened data structure
  - One sheet per configuration section
  - Row-based indexing for nested arrays
  - Parent-child relationships preserved with indexes
- **Filename**: `[original-filename]_SDA_Configuration.xlsx`
- **Features**:
  - **Flattening Strategy**:
    - Nested arrays: Each nested item gets its own row
    - `Row_Index`: Sequential row number
    - `Parent_Index`: Links to parent object
    - Nested object properties: Flattened as `parent.child` columns
  - **Column Prefixes** for nested data:
    - `variableSets.variables.name`
    - `variableSets.variables.type`
    - Preserves full data structure in flat format
  - **Data Handling**:
    - Empty values shown as "-"
    - Null values shown as "null"
    - Arrays shown as comma-separated values
    - Complex objects shown with key properties
- **Use Case**: Data analysis, bulk editing, database imports, reporting

#### Export Process

##### **Exporting to JSON**

1. Make changes to your configuration
2. Verify changes in the table view
3. Click **"Download JSON"** button
4. The modified configuration downloads to your browser's default location
5. Filename matches the original file

##### **Exporting to PDF**

1. Click **"Download PDF"** button
2. The system generates a comprehensive PDF report:
   - Processes all configuration sections
   - Formats tables with proper column widths
   - Applies color coding
   - Adds page numbers and footers
3. PDF automatically downloads
4. Open to review the formatted report

**PDF Structure**:

```
Page 1: Title Page (SAS branding, project name)
Page 2: Document Purpose
Page 3: Table of Contents
Page 4+: Configuration Sections
  - Rules
  - Schemas
  - Lists
  - Organizations
  - Projects
  - Alert Types
  - MCT
```

##### **Exporting to DOCX**

1. Click **"Download DOCX"** button
2. The system generates a Word document:
   - Creates professional title page
   - Formats tables using docx library
   - Applies SAS styling
   - Organizes content by sections
3. DOCX automatically downloads
4. Open in Microsoft Word or compatible editor for further editing

##### **Exporting to Excel**

1. Click **"Download Excel"** button
2. The system creates a multi-sheet Excel workbook:
   - **Sheet Creation**:
     - One sheet per main configuration section
     - Additional sheets for nested data
   - **Flattening Process**:
     - Analyzes data structure
     - Identifies nested arrays and objects
     - Creates row-based flattening for nested arrays
     - Adds index columns for relationships
   - **Column Generation**:
     - Collects all possible columns from all data
     - Creates headers with proper names
     - Adds parent/child relationship columns
3. Excel file automatically downloads
4. Open in Microsoft Excel, Google Sheets, or compatible application

**Excel Flattening Example**:

Original nested structure:

```json
{
  "schema1": {
    "name": "Schema 1",
    "variableSets": {
      "varSet1": {
        "name": "Variable Set 1",
        "variables": [
          { "name": "var1", "type": "string" },
          { "name": "var2", "type": "number" }
        ]
      }
    }
  }
}
```

Flattened Excel output:

```
Row_Index | Parent_Index | name     | variableSets.varSet1.name  | variableSets.varSet1.variables.name | variableSets.varSet1.variables.type
1         | 1            | Schema 1 | Variable Set 1              | var1                                 | string
2         | 1            | Schema 1 | Variable Set 1              | var2                                 | number
```

### Notes Feature

#### Using the Notes Editor

Each tab has its own dedicated notes section:

##### **Accessing Notes**

1. Scroll to the bottom of any tab content
2. The **Notes Section** appears below the data table
3. Click in the notes editor to start typing

##### **Rich Text Formatting**

The notes editor supports full rich text formatting:

**Toolbar Buttons**:

- **B**: Bold text
- **I**: Italic text
- **U**: Underline text
- **• List**: Bullet point list
- **1. List**: Numbered list
- **Font Size Dropdown**: 12px, 14px (default), 16px, 18px, 20px
- **Clear**: Remove all formatting

**Keyboard Shortcuts**:

- `Ctrl+B` or `Cmd+B`: Bold
- `Ctrl+I` or `Cmd+I`: Italic
- `Ctrl+U` or `Cmd+U`: Underline

##### **Auto-Save**

- **Frequency**: Saves automatically after 1 second of inactivity
- **Storage**: Browser local storage (per file, per tab)
- **Persistence**: Notes remain available even after page refresh

##### **Manual Save**

1. Click the **"Save"** button in the notes header
2. Notification appears: "Notes saved successfully!"
3. Notes are saved to browser local storage

##### **Clearing Notes**

1. Click the **"Clear"** button in the notes header
2. Confirm: "Are you sure you want to clear all notes for this tab?"
3. Notes are deleted for the current tab only

##### **Tab-Specific Notes**

- Each tab maintains its own notes
- Switching tabs automatically saves current notes
- Switching tabs automatically loads the new tab's notes
- Notes are associated with the filename + tab combination

#### Notes Storage Structure

```
localStorage:
  tabNotes_[filename]:
    {
      "Rules": "<p>Notes for Rules tab</p>",
      "Organizations": "<p>Notes for Organizations tab</p>",
      ...
    }
```

---

## Kick-off Workshop Tab

### Overview

The **Kick-off Workshop** tab is designed to help you plan, conduct, and document project kick-off sessions. It provides a structured approach to organizing multi-day workshops with sessions, breaks, objectives, participant management, and comprehensive note-taking capabilities.

#### Key Features

- **Multi-Day Workshop Support**: Plan up to 3 days of workshop sessions
- **Dynamic Configuration**: Customize workshop structure, sessions, and breaks
- **Rich Text Note-Taking**: Formatted notes for each topic and session
- **File Attachments**: Attach relevant documents to specific topics
- **Auto-Save**: Automatic saving of all notes and changes
- **Professional Exports**: Generate PDF and DOCX workshop documentation

### Workshop Configuration Setup

#### Opening Configuration Modal

1. Click on the **"Kick-off"** option in the system selector
2. Click the **"⚙️ KICK-OFF SETUP"** button in the Kick-off Overview tab
3. The **Kick-off Workshop Configuration** modal opens

#### Configuration Sections

##### **1. Workshop Metadata**

Configure basic workshop information:

**Fields**:

- **Project Name** (Optional): Name of the project (e.g., "ABC Bank Fraud Detection Implementation")
  - Used in exports and documentation
  - Appears on title pages
- **Client Name** (Optional): Client organization name (e.g., "ABC Bank")

  - Used for personalizing exports
  - Appears in filenames and title pages

- **Workshop Dates** (Optional): Date range for the workshop (e.g., "March 15-17, 2025")

  - Displayed in exports
  - Helps track workshop timeline

- **Location** (Optional): Workshop location (e.g., "Client Office, London")
  - Appears in documentation
  - Provides context for workshop setting

**Placeholder Replacement**:
All metadata fields support **dynamic placeholder replacement**:

- Use `{PROJECT_NAME}`, `{CLIENT_NAME}`, `{LOCATION}`, `{DATES}` in any text field
- Placeholders are automatically replaced in exports and display
- Example: "Welcome to {PROJECT_NAME} kick-off at {CLIENT_NAME}"

##### **2. Introduction Content**

Configure overview information displayed in the Introduction subtab:

**Objectives**:

- **Purpose**: Define what the workshop aims to achieve
- **Format**: Rich text editor with formatting options
- **Example**:
  ```
  • Align on project scope and deliverables
  • Establish project governance and communication
  • Define success criteria
  ```

**Delivery**:

- **Purpose**: Describe how the workshop will be conducted
- **Format**: Rich text editor
- **Example**: "Interactive sessions with live demonstrations and Q&A"

**Audience**:

- **Purpose**: Define who should attend
- **Format**: Rich text editor
- **Example**:
  ```
  • Business stakeholders
  • IT technical team
  • Fraud operations team
  ```

**Client Preparation**:

- **Purpose**: List what the client should prepare
- **Format**: Rich text editor
- **Example**:
  ```
  • Current fraud detection processes documentation
  • Access to test environments
  • Sample data for demonstrations
  ```

**Format of Session**:

- **Purpose**: Describe session structure
- **Format**: Rich text editor
- **Example**: "Each session will include presentation, demonstration, and hands-on exercises"

##### **3. Workshop Structure**

Define the number of days and sessions:

**Number of Days**:

- **Range**: 1-3 days
- **Default**: 3 days
- **Impact**: Determines how many day tabs are created

**Number of Sessions Per Day**:

- **Format**: Separate input for each day
- **Range**: 1-10 sessions per day
- **Default**: 3 sessions per day
- **Impact**: Controls how many session blocks appear in each day

##### **4. Workshop Sessions**

Configure individual sessions for each day:

**Session Configuration Modal**:
Click **"Configure Sessions"** to open the detailed session editor

For each session, configure:

**Basic Information**:

- **Session Title**: Name of the session (e.g., "System Overview and Architecture")

  - Supports placeholder replacement
  - Appears in agenda and session details

- **Start Time**: Session start time (e.g., "09:00")

  - 24-hour or 12-hour format accepted
  - Displayed in agenda

- **End Time**: Session end time (e.g., "10:30")

  - Used for duration calculation
  - Displayed in agenda

- **Delivery**: How the session will be delivered

  - Rich text editor
  - Example: "PowerPoint presentation followed by Q&A"

- **Audience**: Who should attend this session

  - Rich text editor
  - Example: "ALL" or "Technical team only"

- **Objectives**: What the session aims to accomplish
  - Rich text editor
  - Example:
    ```
    • Understand system architecture
    • Review integration points
    • Identify customization requirements
    ```

**Paragraphs (Topics)**:
Each session can have multiple topics/paragraphs:

- **Add Paragraph**: Click to add a new topic
- **Paragraph Title**: Topic name (e.g., "Data Integration Overview")
- **Paragraph Objectives**: Specific objectives for this topic
  - Rich text editor
  - Displayed as description in the UI

**Ordering**:

- **Drag and Drop**: Reorder paragraphs by dragging the grip handle (⋮⋮)
- **Order Number**: Automatically updated as you reorder

##### **5. Workshop Breaks**

Add breaks between sessions:

**Break Configuration**:

- **Day**: Which day the break occurs (1, 2, or 3)
- **Label**: Break description (e.g., "☕ Coffee Break", "🍽 Lunch")
- **Start Time**: When the break starts
- **End Time**: When the break ends
- **Order**: Position in the day's schedule (determines placement in agenda)

**Managing Breaks**:

- **Add Break**: Click "Add Break" button
- **Delete Break**: Click delete (×) button next to break
- **Reorder**: Adjust order number to change position in schedule

**Break Display**:

- Breaks appear in the agenda with yellow highlighting
- Break rows are distinguished from regular sessions
- No delivery or audience information for breaks

##### **6. Participants**

Manage workshop participants:

**Adding Participants**:

1. Click **"Add Participant"** button in modal
2. Fill in participant details:
   - **Name**: Full name
   - **Role**: Job title or role
   - **Organization**: Company/department
   - **Email**: Contact email
   - **Responsibility**: Workshop responsibilities

**Managing Participants**:

- **Edit**: Click in any field to edit inline
- **Delete**: Click "Delete" button to remove participant
- **Auto-Save**: Changes save automatically

**Participant Display**:

- Participants appear in the "Participants" subtab
- Included in exports (PDF and DOCX)
- Used for workshop documentation

##### **7. Saving Configuration**

**Save Process**:

1. Review all configuration fields
2. Click **"Save Configuration"** button at bottom of modal
3. The system:
   - Validates configuration
   - Generates workshop structure
   - Creates day tabs and session blocks
   - Applies configuration to all displays
   - Stores configuration in browser local storage

**Configuration Persistence**:

- Saved to browser local storage
- Restored on page refresh
- Associated with auto-saved notes
- Can be updated anytime by reopening modal

### Workshop Structure

#### Main Tabs

After configuration, the following tabs are available:

##### **1. Kick-off Overview**

Contains three subtabs:

**Introduction Subtab**:

- Displays configured objectives
- Shows delivery format
- Lists audience
- Presents client preparation requirements
- Shows format of session

**Agenda Subtab**:

- **Day 1, Day 2, Day 3** sections (based on configuration)
- For each day:
  - Sessions with times
  - Break periods (highlighted in yellow)
  - Session delivery and audience information
- **Export Button**: "📄 EXPORT AGENDA ONLY (DOCX)"
  - Generates standalone agenda document
  - Includes only agenda tables
  - Useful for pre-workshop distribution

**Participants Subtab**:

- **Participants Table**: Displays all configured participants
  - Name, Role, Organization, Email, Responsibility
  - Editable inline
  - Auto-saves changes
- **Add Participant**: Button to add new participants
- **Delete**: Remove participants individually

**Actions** (Top Right):

- **🗑️ CLEAR ALL NOTES**: Clears all workshop notes and attachments
- **⚙️ KICK-OFF SETUP**: Opens configuration modal

##### **2. Day Tabs (Day 1, Day 2, Day 3)**

Each day tab contains:

**Session Blocks**:
For each configured session:

- **Session Header**:
  - Session title (with start/end times)
  - Expand/collapse button
  - Session summary notes (collapsible)

**Session Content** (when expanded):

- **Session Objectives**: Configured objectives (read-only display)
- **Session Delivery**: Configured delivery method (read-only display)
- **Session Audience**: Configured audience (read-only display)
- **Session Summary Notes**:
  - Rich text editor
  - For overall session notes
  - Auto-saves
  - Exported in final documentation

**Paragraphs/Topics**:
Each topic within the session shows:

- **Topic Title**: Configured paragraph title
- **Topic Objectives**: Description (read-only)
- **Status Dropdown**:
  - "Not Started" (gray)
  - "In Progress" (orange)
  - "Done" (green)
  - Color-coded for visual tracking
  - Auto-saves on change
- **Notes Editor**:
  - Rich text editor for topic notes
  - Full formatting toolbar
  - Auto-saves after 2 seconds of inactivity
  - Supports bullet points, numbered lists, bold, italic, underline
- **Attachments Section**:
  - File upload button
  - List of attached files
  - Download and delete options
  - Appears only when files are attached

### Managing Workshop Content

#### Adding Session Notes

##### **Session Summary Notes**

1. Navigate to the desired day tab
2. Expand the session block by clicking the session header
3. Locate the **Session Summary Notes** section at the bottom of the session
4. Click in the rich text editor
5. Use the formatting toolbar to format your notes:
   - **Bold (B)**: Emphasize important points
   - **Italic (I)**: Add emphasis
   - **Underline (U)**: Highlight key terms
   - **Bullet List (• List)**: Create unordered lists
   - **Numbered List (1. List)**: Create ordered lists
   - **Font Size**: Adjust text size (12px - 20px)
   - **Clear**: Remove all formatting
6. Notes auto-save after 2 seconds of inactivity

**Use Cases for Session Summary**:

- Overall session outcome
- Key decisions made during the session
- Action items assigned
- Follow-up tasks
- Links to external resources

##### **Topic/Paragraph Notes**

1. Expand the session block
2. Scroll to the specific topic/paragraph
3. Update the **Status** dropdown if needed:
   - "Not Started": Not yet discussed
   - "In Progress": Currently being covered
   - "Done": Topic completed
4. Click in the **Notes** editor below the status
5. Format your notes using the rich text toolbar
6. Notes auto-save automatically

**Best Practices for Topic Notes**:

- Capture specific discussion points
- Note any questions or concerns raised
- Document decisions specific to this topic
- List resources or examples discussed
- Record attendee feedback

#### Managing Status

The status system helps track workshop progress:

**Status Options**:

1. **Not Started** (Gray):

   - Default state for new topics
   - Topic hasn't been discussed yet
   - Useful for pre-workshop planning

2. **In Progress** (Orange):

   - Topic currently being discussed
   - Partial completion
   - May require follow-up

3. **Done** (Green):
   - Topic fully covered
   - All objectives met
   - Ready for sign-off

**Visual Indicators**:

- Status dropdown is color-coded
- Easy to scan workshop progress at a glance
- Helps identify incomplete topics

**Updating Status**:

1. Locate the topic's status dropdown
2. Click the dropdown
3. Select the new status
4. Status updates immediately and auto-saves

### File Attachments

#### Attaching Files to Topics

Each topic/paragraph can have multiple file attachments:

##### **Uploading Files**

1. Scroll to the topic where you want to attach files
2. Click the **"Attach File"** button below the notes editor
3. File selection dialog opens
4. Select one or more files (multiple selection supported)
5. Files are uploaded and processed:
   - **Size Limit**: 5MB per file
   - **Format**: Any file type supported
   - **Encoding**: Files are Base64 encoded for storage
6. Files appear in the **Attachments** section

##### **File Display**

Attached files are displayed with:

- **File Icon**: 📄
- **Filename**: Original filename
- **File Size**: Displayed in human-readable format (KB, MB)
- **Actions**:
  - **⬇ Download**: Download the file
  - **🗑 Delete**: Remove the attachment

##### **Downloading Files**

1. Locate the file in the attachments list
2. Click the **"⬇ Download"** button
3. File downloads to your browser's default location
4. Original filename is preserved

##### **Deleting Files**

1. Click the **"🗑 Delete"** button next to the file
2. Confirm deletion: "Are you sure you want to delete this file?"
3. File is removed from storage
4. Attachments list updates

##### **Attachments Section Visibility**

- **Hidden**: When no files are attached
- **Visible**: When files are attached (shows file list)

#### Use Cases for File Attachments

- **Meeting Materials**: Attach presentations, handouts
- **Screenshots**: Capture important visuals from discussions
- **Documentation**: Attach reference documents, specifications
- **Examples**: Sample data, configuration files
- **Diagrams**: Architecture diagrams, process flows

### Auto-Save Features

The Kick-off Workshop has comprehensive auto-save functionality:

#### What Gets Auto-Saved

1. **Session Summary Notes**:

   - Frequency: 2 seconds after typing stops
   - Storage: Browser local storage
   - Key: `kickoff_data` → `sessions` → `{day}_{session}_summary`

2. **Topic/Paragraph Notes**:

   - Frequency: 2 seconds after typing stops
   - Storage: Browser local storage
   - Key: `kickoff_data` → `sessions` → `{day}_{session}_{paragraph}`

3. **Status Updates**:

   - Frequency: Immediately on change
   - Storage: Browser local storage
   - Key: Same as paragraph notes

4. **Participant Data**:

   - Frequency: 2 seconds after typing stops
   - Storage: Browser local storage
   - Key: `kickoff_data` → `participants`

5. **File Attachments**:

   - Frequency: Immediately after upload
   - Storage: Browser local storage (Base64 encoded)
   - Key: `kickoff_data` → `files` → `{day}_{session}_{paragraph}`

6. **Workshop Configuration**:
   - Frequency: Immediately on save button click
   - Storage: Browser local storage
   - Key: `workshop_config`

#### Auto-Save Indicators

**Visual Feedback**:

- **Toast Notification** appears at bottom-right:
  - Green checkmark icon (✓)
  - "Kick-off data auto-saved at [time]"
  - Fades out after 3 seconds

**Timestamp**:

- `kickoff_autosave_timestamp` stored in local storage
- Used for recovery information display

#### Data Recovery

**On Page Load**:

1. System checks for saved data: `kickoff_data`
2. If found:
   - Restores all notes
   - Restores status selections
   - Restores participant information
   - Displays attached files
   - **Recovery Banner** may appear (optional):
     - "Auto-saved notes restored from [date] at [time]"
     - Dismissible with × button
     - Auto-disappears after 10 seconds

**Manual Recovery**:

- No manual recovery needed
- All saves are automatic and continuous
- Data persists across browser sessions

#### Clearing Auto-Saved Data

**Option 1: Clear All Workshop Data**:

1. Click **"🗑️ CLEAR ALL NOTES"** button in Kick-off Overview
2. Confirm: "Are you sure you want to clear ALL workshop data?"
3. System removes:
   - All notes
   - All status updates
   - All file attachments
   - Participant auto-saved data (notes only, not configuration)
4. **Note**: Workshop structure (sessions, breaks, objectives) is preserved

**Option 2: Browser Tools**:

1. Open browser developer tools (F12)
2. Go to Application/Storage tab
3. Expand Local Storage
4. Delete `kickoff_data` key manually

### Exporting Workshop Documentation

#### Export Options

The Kick-off Workshop provides three export options:

##### **1. Full Workshop PDF**

**Purpose**: Generate a comprehensive PDF report of the entire workshop

**Button**: "📄 Export as PDF" in the Kick-off Overview actions

**Content Includes**:

1. **Title Page**:

   - "Business Implementation Workbook – Kick-off Workshop"
   - Project name (from configuration)
   - Client name
   - Workshop dates
   - Location

2. **Workshop Agenda**:

   - All days with sessions and breaks
   - Session times, delivery, and audience
   - Color-coded breaks (yellow background)
   - Professional table formatting

3. **Workshop Participants**:

   - Complete participant list with all details
   - Name, role, organization, email, responsibility

4. **Session Details & Notes**:
   - For each day and session:
     - Session title with number
     - Session times
     - Objectives (from configuration)
     - Delivery method
     - Audience
     - Each topic with:
       - Topic title (NO emoji)
       - Status (color-coded)
       - Topic objectives
       - Topic notes (formatted text with light gray boxes)
     - Session summary notes (at the end, in light gray boxes)

**Formatting Features**:

- **SAS Blue Headers**: RGB(0, 109, 207)
- **Color-Coded Status**:
  - Done: Green RGB(34, 139, 34)
  - In Progress: Orange RGB(255, 140, 0)
  - Not Started: Gray RGB(102, 102, 102)
- **Notes Boxes**: Light gray background RGB(250, 250, 250) with borders
- **Professional Fonts**: Standard PDF fonts
- **Page Numbering**: Automatic page numbers
- **Proper Page Breaks**: Content flows naturally across pages

**HTML to Plain Text Conversion**:

- All rich text notes are converted to plain text
- Line breaks preserved
- Bullet points converted to "• " characters
- HTML entities removed
- Long text wrapped appropriately

**Filename**: `Kickoff_Workshop_{CLIENT_NAME}_{DATE}.pdf`

**Process**:

1. Click "Export as PDF" button
2. System collects all data:
   - Configuration metadata
   - Agenda from all days
   - Participants
   - All notes from all sessions and topics
3. Generates PDF using jsPDF library
4. Applies SAS branding and formatting
5. Automatically downloads to browser

**Use Cases**:

- Post-workshop documentation
- Stakeholder distribution
- Project archive
- Management reporting

##### **2. Full Workshop DOCX**

**Purpose**: Generate an editable Word document of the entire workshop

**Button**: "📄 Export as DOCX" in the Kick-off Overview actions

**Content Includes**:

- Same structure as PDF export
- Editable Word format
- Professional formatting with SAS colors
- Calibri font throughout

**Formatting Features**:

- **Title Page**: Professional SAS-branded title page
- **Headings**: Styled heading levels (H1, H2, H3)
- **Tables**: Formatted tables with borders and shading
- **Colors**: SAS blue for headers and accents
- **Fonts**: Calibri (default), consistent sizing
- **Spacing**: Professional paragraph and heading spacing
- **Line Breaks**: Properly preserved from rich text notes

**Text Handling**:

- Rich text notes converted to Word format
- Line breaks explicitly created using TextRun breaks
- HTML formatting preserved where possible
- Lists converted to Word bullet/number lists

**Filename**: `Kickoff_Workshop_{CLIENT_NAME}_{DATE}.docx`

**Process**:

1. Click "Export as DOCX" button
2. System uses docx.js library to build document
3. Creates structured Word document
4. Applies SAS styling
5. Automatically downloads to browser

**Use Cases**:

- Editable deliverables for clients
- Internal review and editing
- Custom formatting needs
- Integration with other Word documents

##### **3. Agenda Only DOCX**

**Purpose**: Export just the workshop agenda as a standalone Word document

**Button**: "📄 EXPORT AGENDA ONLY (DOCX)" in the Agenda subtab

**Content Includes**:

- Title page (minimal)
- Workshop agenda tables for all days
- Session times, titles, delivery, audience
- Breaks highlighted in yellow
- **Does NOT include**:
  - Participants list
  - Session notes
  - Topic notes
  - Status information

**Formatting**:

- Same professional styling as full DOCX
- Landscape orientation for wide tables
- Color-coded breaks
- SAS blue headers

**Filename**: `Kickoff_Agenda_{CLIENT_NAME}_{DATE}.docx`

**Use Cases**:

- Pre-workshop distribution to participants
- Quick reference agenda
- Calendar invitations
- Meeting scheduling

#### Export Process Details

**Data Preparation**:
All exports use the `prepareKickoffContent()` method which:

1. Loads workshop configuration
2. Collects metadata
3. Gathers saved session data from local storage
4. Builds structured content object:
   - Title page
   - Agenda
   - Participants
   - Session details with notes

**Placeholder Replacement**:
During export, all placeholders are replaced:

- `{PROJECT_NAME}` → Actual project name
- `{CLIENT_NAME}` → Actual client name
- `{LOCATION}` → Actual location
- `{DATES}` → Actual workshop dates

**HTML Stripping**:
Rich text notes are converted:

- `<br>` → newlines
- `</p>` → newlines
- `</div>` → newlines
- `</li>` → newlines
- `<li>` → bullet points "• "
- All other HTML tags removed
- Multiple whitespace collapsed

**Emoji Removal** (PDF/DOCX):

- All emojis removed for professional appearance
- Uses regex to strip non-ASCII characters
- Applied to titles, labels, and section headers

---

## Advanced Features

### Default Schema System

The SDA system includes intelligent default schema handling:

#### Schema Inference

When adding new items, the system infers the correct structure:

1. **From Existing Data**: Uses the first existing item as a template
2. **From Parent Tab Schema**: Looks up default schema for the tab type
3. **Consistent Schema**: For variables and nested arrays, ensures consistency across all sets

#### Deep Cloning

For complex structures (like Reusable Message Schemas):

- Creates a deep clone of existing objects
- Replaces values with defaults (empty strings, empty arrays, null)
- Preserves the entire structure including deeply nested properties

#### Default Values

Field defaults are intelligent based on field name and type:

- **Publishing Destination**: `null`
- **Boolean fields**: `false`
- **Relation fields**: `[]` (empty array)
- **Text fields**: `""` (empty string)
- **Numbers**: `0`

### Automatic Key Renumbering

#### Renumbering on Delete

When you delete an object:

1. System detects the key pattern (e.g., `rule_1`, `rule_2`, `rule_3`)
2. After deletion of `rule_2`, automatically renumbers:
   - `rule_3` becomes `rule_2`
   - `rule_4` becomes `rule_3`
   - etc.
3. Display names update to match
4. Maintains sequential numbering

#### Supported Patterns

Renumbering works for these patterns:

- `Node 1`, `Node 2`, etc.
- `Rule 1`, `Rule 2`, etc.
- `Item 1`, `Item 2`, etc.
- `Organization 1`, `Organization 2`, etc.
- Any pattern: `[Word(s)] [Number]`

### Type Conversion System

#### Automatic Type Detection

The system converts string inputs to proper types:

```javascript
// Numbers
"123" → 123
"45.67" → 45.67

// Booleans
"true" → true
"false" → false

// Null
"null" → null

// Arrays
"[]" → []

// Objects
"{}" → {}
```

#### Publishing Destination Special Handling

- Empty string → `null`
- "null" → `null`
- Any other value → preserved as-is
- Display always shows "null" for null values

### Validation System

#### Tab-Specific Mandatory Fields

Each tab has predefined mandatory fields:

**Rules**:

- `name` (text)
- `enabled` (boolean)

**Organizations**:

- `name` (text)
- `organizationId` (text)

**Projects**:

- `name` (text)
- `projectId` (text)

**Lists**:

- `name` (text)

**Alert Types**:

- `name` (text)
- `code` (text)

#### Nested Field Validation

Mandatory fields also apply to nested structures:

- `variables` array in Variable Sets: `name`, `type`
- `listRelations`: `listName`
- `userRelations`: `userId`
- `roleRelations`: `roleId`

### Browser Compatibility

#### Local Storage

All data persistence uses browser local storage:

- **Capacity**: Typically 5-10MB per domain
- **Persistence**: Data survives page refreshes and browser restarts
- **Privacy**: Data stays on your computer, not sent to any server

#### Supported Browsers

- **Chrome**: Fully supported (recommended)
- **Firefox**: Fully supported
- **Edge**: Fully supported
- **Safari**: Fully supported
- **Mobile Browsers**: Supported but may have limited file upload capabilities

---

## Troubleshooting

### Common Issues

#### Issue: "JSON parse error"

**Cause**: Invalid JSON file structure

**Solution**:

1. Validate your JSON file using a JSON validator (e.g., jsonlint.com)
2. Check for:
   - Missing or extra commas
   - Unclosed brackets or braces
   - Invalid characters
   - Proper quote usage

#### Issue: "Download JSON button is disabled"

**Cause**: No changes have been made to the configuration

**Solution**:

1. Make at least one change to any field
2. The button will enable automatically
3. Alternatively, use "Download PDF" or "Download DOCX" which are always enabled

#### Issue: "Notes disappeared after page refresh"

**Cause**: Browser privacy settings or incognito mode

**Solution**:

1. Check if you're in incognito/private browsing mode
2. Enable cookies and local storage in browser settings
3. Try using a standard (non-private) browser window
4. Check browser storage using F12 → Application → Local Storage

#### Issue: "Mandatory field validation not showing"

**Cause**: Validation triggers after user adds objects

**Solution**:

1. Add at least one new object to any tab
2. Validation system activates
3. Empty mandatory fields will highlight in red
4. Fill in mandatory fields to clear validation errors

#### Issue: "Attached files not appearing"

**Cause**: File size exceeds 5MB limit

**Solution**:

1. Check file size (must be ≤ 5MB)
2. Compress large files before uploading
3. Try uploading one file at a time
4. Check browser console (F12) for error messages

#### Issue: "Export taking too long"

**Cause**: Large configuration file or complex nested data

**Solution**:

1. Be patient - complex files can take 10-30 seconds
2. Check browser console for progress
3. Don't click export multiple times
4. Try exporting individual tabs instead of full config

#### Issue: "Can't edit nested data"

**Cause**: Not navigating into nested structure

**Solution**:

1. Look for expandable cells with "📋 Open nested field" button
2. Click the button to navigate into nested data
3. Use breadcrumb navigation to move back up
4. Ensure you're in Table view, not JSON view

#### Issue: "Workshop configuration not saving"

**Cause**: Browser local storage is full or disabled

**Solution**:

1. Clear browser cache and local storage
2. Check browser storage settings
3. Try in a different browser
4. Reduce number of file attachments
5. Export workshop data before clearing storage

### Error Messages

#### "Error parsing JSON file"

- **Meaning**: The JSON file has syntax errors
- **Action**: Use a JSON validator to fix syntax errors

#### "No data to display"

- **Meaning**: The selected tab/section is empty
- **Action**: Use "Add Object" or "Add Row" to add data

#### "This field is mandatory"

- **Meaning**: A required field is empty
- **Action**: Enter a value in the highlighted field

#### "An item with this identifier already exists"

- **Meaning**: Attempting to rename to an existing key
- **Action**: Choose a different name

### Data Loss Prevention

#### Best Practices to Prevent Data Loss

1. **Export Regularly**:

   - Export your modified JSON after major changes
   - Keep backups of original and modified files

2. **Browser Warnings**:

   - The system automatically saves notes and workshop data
   - Don't clear browser data without exporting first

3. **Use Standard Browsers**:

   - Avoid incognito/private mode for extended sessions
   - Use desktop browsers for best experience

4. **Local Storage Monitoring**:
   - Open F12 → Application → Local Storage
   - Check `tabNotes_[filename]` and `kickoff_data` keys
   - Size should be less than 5MB for optimal performance

---

## Best Practices

### SDA Configuration Management

#### Workflow Recommendations

1. **Before Loading**:

   - Create a backup of your original JSON file
   - Document any known issues or special considerations

2. **During Editing**:

   - Work on one tab at a time
   - Use the Notes feature to document changes
   - Export JSON periodically (every 30-60 minutes)
   - Validate mandatory fields as you go

3. **Before Exporting**:

   - Review all changes in Table view
   - Check mandatory field validation summary
   - Preview changes in JSON view if needed
   - Add final notes for documentation

4. **After Exporting**:
   - Test exported JSON in target system
   - Keep both original and modified files
   - Archive PDF/DOCX exports for documentation
   - Share Excel exports with stakeholders for review

#### Change Management

1. **Track Changes**:

   - Use Notes to document why changes were made
   - Record business justification for rule modifications
   - Note stakeholder approvals

2. **Version Control**:

   - Use meaningful filenames with dates
   - Example: `SDA_Config_v1.2_2025-12-06.json`
   - Keep change log in Notes section

3. **Review Process**:
   - Export PDF for stakeholder review
   - Use Excel export for data analysis
   - Get sign-off before deploying changes

#### Data Quality

1. **Mandatory Fields**:

   - Fill all mandatory fields immediately after adding objects
   - Don't leave validation errors
   - Use validation summary to identify missing fields

2. **Consistent Naming**:

   - Follow naming conventions for rules, schemas, lists
   - Use descriptive names (avoid "test", "temp", etc.)
   - Apply consistent capitalization

3. **Publishing Destinations**:
   - Set to `null` if not used
   - Verify correct destination if specified
   - Document usage in Notes

### Kick-off Workshop Best Practices

#### Pre-Workshop Preparation

1. **Configuration Setup**:

   - Complete workshop configuration at least 1 week before workshop
   - Set realistic session times with buffer
   - Add breaks every 90-120 minutes
   - Define clear objectives for each session

2. **Participant Management**:

   - Add all participants with complete information
   - Verify email addresses
   - Document responsibilities clearly
   - Share agenda with participants in advance

3. **Content Preparation**:
   - Review session objectives and align with project goals
   - Prepare any required materials
   - Test file attachments
   - Create templates for common notes

#### During Workshop

1. **Note-Taking**:

   - Assign a dedicated note-taker
   - Use rich text formatting for clarity
   - Capture decisions, action items, and follow-ups
   - Update status as topics are completed

2. **File Management**:

   - Attach relevant files immediately after discussion
   - Use descriptive filenames
   - Keep file sizes under 5MB
   - Organize attachments by topic

3. **Status Tracking**:
   - Update status in real-time
   - Use "In Progress" for ongoing discussions
   - Mark "Done" only when fully completed
   - Review incomplete items at end of day

#### Post-Workshop

1. **Documentation**:

   - Export full workshop PDF within 24 hours
   - Generate DOCX for client deliverable
   - Share with all participants
   - Archive in project repository

2. **Follow-Up**:

   - Review action items from notes
   - Create tasks in project management system
   - Schedule follow-up sessions for incomplete topics
   - Send thank-you notes to participants

3. **Lessons Learned**:
   - Note what worked well in workshop Notes
   - Document improvements for next workshop
   - Update configuration for future use
   - Share best practices with team

#### Collaboration

1. **Screen Sharing**:

   - Display workshop interface during sessions
   - Update notes live as you discuss
   - Show participants their input in real-time

2. **Offline Capability**:

   - Export agenda before workshop for offline reference
   - Take notes in offline mode (will save to local storage)
   - Sync when connection restored

3. **Multiple Facilitators**:
   - Only one person should edit at a time (local storage limitation)
   - Assign note-taker role explicitly
   - Consider using second screen for reference materials

### Export Best Practices

#### When to Export

1. **JSON**:

   - After every major editing session
   - Before testing changes
   - Before sharing with technical team

2. **PDF**:

   - For stakeholder reviews
   - For documentation archives
   - For approval workflows

3. **DOCX**:

   - When further editing is needed
   - For client deliverables
   - For customization and branding

4. **Excel**:
   - For data analysis
   - For bulk review by business teams
   - For database imports

#### File Naming

Use consistent, descriptive filenames:

**SDA Exports**:

```
SDA_Config_v1.0_2025-12-06.json
SDA_Report_ClientName_2025-12-06.pdf
SDA_Documentation_ClientName_2025-12-06.docx
SDA_DataExport_ClientName_2025-12-06.xlsx
```

**Kick-off Exports**:

```
Kickoff_Workshop_ABCBank_2025-03-15.pdf
Kickoff_Workshop_ABCBank_2025-03-15.docx
Kickoff_Agenda_ABCBank_2025-03-15.docx
```

### Performance Optimization

1. **Large Files**:

   - Break down very large configurations into multiple files
   - Export and reload if browser becomes sluggish
   - Clear browser cache periodically

2. **File Attachments**:

   - Compress images before uploading
   - Use PDF instead of Word documents when possible
   - Limit attachments to truly necessary files

3. **Rich Text Notes**:

   - Avoid excessive formatting
   - Keep notes concise and focused
   - Use bullet points instead of paragraphs

4. **Browser Management**:
   - Close unnecessary tabs
   - Use latest browser version
   - Disable unnecessary extensions during use

---

## Conclusion

The **SFD Configuration Manager** is a powerful tool for managing SAS fraud detection configurations and conducting professional kick-off workshops. By following the guidelines and best practices in this user guide, you'll be able to:

- Efficiently manage complex SAS Detection Architecture configurations
- Conduct well-organized, documented kick-off workshops
- Generate professional documentation for stakeholders
- Maintain high data quality and consistency
- Collaborate effectively with project teams

For additional support or questions, please contact your system administrator or refer to the SAS documentation.

---

**Document Version:** 1.0  
**Last Updated:** December 2025  
**Author:** SFD Configuration Manager Development Team
