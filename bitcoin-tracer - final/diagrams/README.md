# Diagram Exports - Enhanced SVG Format

This folder contains **enhanced SVG diagrams** with improved layouts, better spacing, and reduced overlapping for maximum clarity.

## ✨ Improvements in This Version

- **Larger canvas sizes** - More room between elements to prevent crowding
- **Better text positioning** - Clear, readable labels without overlap
- **Optimized spacing** - Increased margins and padding between components
- **Improved layouts** - Reorganized to reduce visual clutter
- **Enhanced typography** - Better font sizes and visual hierarchy
- **Color-coded elements** - Where applicable, for better visual organization

## 📋 Diagrams Included

### 1. **use-case-diagram.svg**
Functional modeling with 3 clear phases: Input → Processing → Output
- Actor connections clearly labeled
- Phase separation for better understanding
- Reduced line overlapping

### 2. **static-class-diagram.svg**
Core class structure with improved spacing
- FlaskApp, BitcoinTracer, EthereumTracer, GraphBuilder
- Better method visibility
- Clear dependency relationships

### 3. **domain-model-diagram.svg**
Complete data model with 3 logical layers
- Input Layer: TraceQuery, TraceResult, Transaction, Address
- Graph Model: GraphNode, GraphEdge, PatternFlag
- Results: EndReceiver
- Better positioned relationship lines

### 4. **activity-diagram.svg**
Comprehensive process flow diagram
- User submission to completion
- Blockchain selection branching
- Input type detection with clear paths
- Better decision point visualization

### 5. **class-diagram.svg**
Architecture and interface implementations
- AnalyzerController (web controller)
- Tracer interface with implementations
- BitcoinTracer & EthereumTracer details
- GraphBuilder & TraceResult relationships

### 6. **package-diagram.svg**
Layered architecture with clear dependencies
- Presentation Layer (UI, styles, D3.js)
- Application Layer (Flask app)
- Domain Layer (Tracers, GraphBuilder)
- External Systems (APIs, libraries)
- Color-coded for easy identification

## 🖥️ How to View Diagrams

### In VS Code
1. Right-click any `.svg` file
2. Select "Open Preview" or "Open with Browser"
3. Use browser zoom (Ctrl/Cmd +/-) to view details

### In Web Browser
1. Drag and drop any `.svg` file into your browser, OR
2. Open file directly with your browser
3. All text and lines remain crisp at any zoom level

### Online Viewers
- https://svgviewer.dev/
- https://www.svgopen.org/
- Most browsers have built-in SVG support

## 📊 Technical Details

### Canvas Sizes (Optimized)
- Use Case: 1600×1000 px
- Static Class: 1500×1100 px
- Domain Model: 1800×1200 px
- Activity: 1600×1100 px
- Class Diagram: 1600×1000 px
- Package: 1700×1100 px

### Layout Improvements
- Hierarchical positioning to minimize line crossing
- Generous spacing (100-150px margins between elements)
- Centered, properly aligned text
- Optimized connection line paths
- Clear visual hierarchy via typography

### Typography
- Consistent font sizes per level
- Proper line height for multi-line labels
- No text overflow beyond boundaries
- Readable color contrast

## ✅ Why SVG Format?

SVG (Scalable Vector Graphics) is ideal for technical diagrams:
- **Scalable**: Crisp at any zoom level without quality loss
- **Editable**: Can be modified with SVG editors if needed
- **Lightweight**: Smaller file sizes than PNG/JPEG
- **Accessible**: Text is selectable and searchable
- **Print-friendly**: Perfect vector output for documentation
- **Web-friendly**: Direct embedding in HTML support

## 🔄 Regenerating Diagrams

These diagrams are generated from Mermaid code in `../README.md`:

```bash
# Using mermaid-cli
npm install -g @mermaid-js/mermaid-cli
mmdc -i ../README.md -o ./ --svg
```

Or manually via https://mermaid.live/:
1. Copy Mermaid code from README.md
2. Paste into mermaid.live
3. Export as SVG
4. Save to this folder

---

**Format**: SVG (Scalable Vector Graphics)  
**Last Updated**: 2026-05-01  
**Best Viewed At**: 1920×1080 or higher resolution

