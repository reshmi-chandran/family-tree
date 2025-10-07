# Family Tree Layout System - Architecture Document

## Overview

This document outlines the architecture for a production-ready family tree layout engine built with Avalonia 11 and C#/.NET. The system implements a deterministic graph layout algorithm that handles complex real-world genealogy scenarios including multiple marriages, 4+ generations, and various family structures.

## System Requirements

### Functional Requirements
- **Deterministic Layout**: Same input always produces same output
- **Generational Layering**: All persons in same generation share same Y-coordinate
- **Spouse Grouping**: Spouses grouped as rigid blocks with horizontal connecting lines
- **Children Ordering**: Oldest to youngest, single child centered, multiple children with horizontal support lines
- **Multiple Marriages**: Support for multiple marriages per person
- **Drag Interactions**: Maintain visual connectivity during dragging
- **Off-viewport Placement**: Efficient handling of large trees
- **Data Validation**: Robust handling of invalid/missing data

### Non-Functional Requirements
- **Performance**: Efficient rendering for large family trees (100+ nodes)
- **Maintainability**: Clean, testable, modular design
- **Extensibility**: Easy to add new layout features
- **Reliability**: No crashes on invalid data

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
├─────────────────────────────────────────────────────────────┤
│  FamilyTreeView  │  LayoutSettings  │  InteractionHandler   │
├─────────────────────────────────────────────────────────────┤
│                    Layout Engine Layer                       │
├─────────────────────────────────────────────────────────────┤
│  IFamilyTreeLayout  │  SugiyamaPipeline  │  IncrementalUpdate │
├─────────────────────────────────────────────────────────────┤
│                    Core Algorithm Modules                    │
├─────────────────────────────────────────────────────────────┤
│  LayeringModule  │  OrderingModule  │  CompactionModule      │
├─────────────────────────────────────────────────────────────┤
│                    Data Access Layer                         │
├─────────────────────────────────────────────────────────────┤
│  PersonRepository  │  RelationRepository  │  SQLiteContext    │
├─────────────────────────────────────────────────────────────┤
│                    Domain Models                             │
├─────────────────────────────────────────────────────────────┤
│  Person  │  Relation  │  RelationType  │  FamilyTreeNode      │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Domain Models

#### Person
```csharp
public class Person
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime? BirthDate { get; set; }
    public DateTime? DeathDate { get; set; }
    public Gender Gender { get; set; }
    public List<Relation> Relations { get; set; }
}
```

#### Relation
```csharp
public class Relation
{
    public int Id { get; set; }
    public int PersonId { get; set; }
    public int RelatedPersonId { get; set; }
    public RelationType Type { get; set; }
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public Person Person { get; set; }
    public Person RelatedPerson { get; set; }
}
```

#### RelationType
```csharp
public enum RelationType
{
    Parent,
    Child,
    Spouse,
    Sibling
}
```

#### FamilyTreeNode
```csharp
public class FamilyTreeNode
{
    public Person Person { get; set; }
    public Point Position { get; set; }
    public Size Size { get; set; }
    public List<FamilyTreeNode> Children { get; set; }
    public List<FamilyTreeNode> Spouses { get; set; }
    public int Generation { get; set; }
    public int OrderInGeneration { get; set; }
}
```

### 2. Layout Engine Interface

#### IFamilyTreeLayout
```csharp
public interface IFamilyTreeLayout
{
    Task<LayoutResult> CalculateLayoutAsync(IEnumerable<Person> persons);
    Task<LayoutResult> UpdateLayoutAsync(LayoutResult currentLayout, Person draggedPerson, Point newPosition);
    LayoutSettings Settings { get; set; }
    event EventHandler<LayoutProgressEventArgs> LayoutProgress;
}
```

#### LayoutResult
```csharp
public class LayoutResult
{
    public Dictionary<int, FamilyTreeNode> Nodes { get; set; }
    public List<ConnectionLine> Connections { get; set; }
    public Size TotalSize { get; set; }
    public TimeSpan CalculationTime { get; set; }
    public bool IsValid { get; set; }
}
```

### 3. Sugiyama Pipeline Implementation

#### SugiyamaLayoutPipeline
```csharp
public class SugiyamaLayoutPipeline : IFamilyTreeLayout
{
    private readonly ILayeringModule _layeringModule;
    private readonly IOrderingModule _orderingModule;
    private readonly ICompactionModule _compactionModule;
    private readonly IIncrementalUpdateModule _incrementalModule;

    public async Task<LayoutResult> CalculateLayoutAsync(IEnumerable<Person> persons)
    {
        // 1. Build graph structure
        var graph = BuildFamilyGraph(persons);
        
        // 2. Layer assignment
        var layeredGraph = await _layeringModule.AssignLayersAsync(graph);
        
        // 3. Crossing minimization
        var orderedGraph = await _orderingModule.MinimizeCrossingsAsync(layeredGraph);
        
        // 4. Horizontal compaction
        var compactedGraph = await _compactionModule.CompactHorizontallyAsync(orderedGraph);
        
        // 5. Generate layout result
        return GenerateLayoutResult(compactedGraph);
    }
}
```

### 4. Core Algorithm Modules

#### ILayeringModule
```csharp
public interface ILayeringModule
{
    Task<LayeredGraph> AssignLayersAsync(FamilyGraph graph);
    Task<LayeredGraph> UpdateLayersAsync(LayeredGraph graph, Person movedPerson);
}
```

**Responsibilities:**
- Assign generation numbers to all persons
- Handle multiple marriage scenarios
- Ensure proper parent-child relationships
- Validate generational consistency

#### IOrderingModule
```csharp
public interface IOrderingModule
{
    Task<OrderedGraph> MinimizeCrossingsAsync(LayeredGraph graph);
    Task<OrderedGraph> OptimizeSpouseOrderingAsync(OrderedGraph graph);
    Task<OrderedGraph> OptimizeChildrenOrderingAsync(OrderedGraph graph);
}
```

**Responsibilities:**
- Minimize edge crossings between layers
- Order spouses (man on left, stable fallback)
- Order children (oldest to youngest)
- Handle multiple children with support lines

#### ICompactionModule
```csharp
public interface ICompactionModule
{
    Task<CompactedGraph> CompactHorizontallyAsync(OrderedGraph graph);
    Task<CompactedGraph> OptimizeSpacingAsync(CompactedGraph graph);
    Task<CompactedGraph> HandleOffViewportAsync(CompactedGraph graph);
}
```

**Responsibilities:**
- Horizontal compaction to minimize width
- Optimal spacing between nodes
- Off-viewport placement for large trees
- Maintain visual connectivity

#### IIncrementalUpdateModule
```csharp
public interface IIncrementalUpdateModule
{
    Task<LayoutResult> UpdateForDragAsync(LayoutResult currentLayout, Person draggedPerson, Point newPosition);
    Task<bool> ValidateDragConstraintAsync(LayoutResult layout, Person draggedPerson, Point newPosition);
}
```

**Responsibilities:**
- Incremental updates during drag operations
- Maintain visual connectivity constraints
- Optimize performance for real-time updates
- Validate drag constraints

### 5. Presentation Layer

#### FamilyTreeView (Avalonia)
```csharp
public class FamilyTreeView : UserControl
{
    private readonly IFamilyTreeLayout _layoutEngine;
    private readonly Canvas _canvas;
    private readonly InteractionHandler _interactionHandler;
    
    public async Task LoadFamilyTreeAsync(IEnumerable<Person> persons)
    {
        var layout = await _layoutEngine.CalculateLayoutAsync(persons);
        RenderLayout(layout);
    }
    
    private void RenderLayout(LayoutResult layout)
    {
        // Render nodes and connections on Avalonia Canvas
    }
}
```

#### InteractionHandler
```csharp
public class InteractionHandler
{
    public event EventHandler<PersonDraggedEventArgs> PersonDragged;
    public event EventHandler<PersonSelectedEventArgs> PersonSelected;
    
    public async Task HandleDragAsync(Person person, Point newPosition)
    {
        if (await ValidateDragConstraintAsync(person, newPosition))
        {
            await UpdateLayoutAsync(person, newPosition);
        }
    }
}
```

### 6. Data Access Layer

#### PersonRepository
```csharp
public interface IPersonRepository
{
    Task<IEnumerable<Person>> GetAllPersonsAsync();
    Task<Person> GetPersonByIdAsync(int id);
    Task<IEnumerable<Person>> GetPersonsByGenerationAsync(int generation);
    Task SavePersonAsync(Person person);
}
```

#### RelationRepository
```csharp
public interface IRelationRepository
{
    Task<IEnumerable<Relation>> GetRelationsByPersonIdAsync(int personId);
    Task<IEnumerable<Relation>> GetRelationsByTypeAsync(RelationType type);
    Task SaveRelationAsync(Relation relation);
}
```

## Layout Algorithm Details

### Sugiyama Algorithm Implementation

1. **Graph Construction**
   - Build directed acyclic graph (DAG) from family relationships
   - Handle multiple marriages by creating spouse nodes
   - Validate data integrity

2. **Layer Assignment**
   - Assign generations based on parent-child relationships
   - Handle complex scenarios (adoption, step-parents)
   - Ensure all spouses in same generation

3. **Crossing Minimization**
   - Use barycenter method for initial ordering
   - Apply median method for refinement
   - Minimize edge crossings between layers

4. **Horizontal Compaction**
   - Use longest path algorithm for initial positioning
   - Apply compaction to minimize total width
   - Handle off-viewport placement

5. **Incremental Updates**
   - Maintain layout constraints during drag
   - Use local optimization for performance
   - Validate connectivity constraints

## Configuration and Settings

### LayoutSettings
```csharp
public class LayoutSettings
{
    public double NodeWidth { get; set; } = 120;
    public double NodeHeight { get; set; } = 80;
    public double HorizontalSpacing { get; set; } = 50;
    public double VerticalSpacing { get; set; } = 100;
    public double SpouseLineLength { get; set; } = 40;
    public double ChildrenLineLength { get; set; } = 30;
    public bool ShowBirthDates { get; set; } = true;
    public bool ShowDeathDates { get; set; } = true;
    public GenderDisplayOrder SpouseOrder { get; set; } = GenderDisplayOrder.MaleLeft;
}
```

## Error Handling and Validation

### Data Validation
- Validate person IDs (non-zero, unique)
- Validate relationship consistency
- Handle missing birth/death dates
- Validate generational relationships

### Layout Validation
- Ensure all nodes are positioned
- Validate connection lines
- Check for overlaps
- Verify generational consistency

### Error Recovery
- Graceful degradation for invalid data
- Fallback layouts for edge cases
- User-friendly error messages
- Logging for debugging

## Performance Considerations

### Optimization Strategies
- **Lazy Loading**: Load only visible portions of large trees
- **Caching**: Cache layout calculations for unchanged data
- **Incremental Updates**: Update only affected portions during drag
- **Virtualization**: Render only visible nodes for very large trees

### Memory Management
- Dispose of unused layout objects
- Use weak references for event handlers
- Implement proper cleanup in disposal pattern

## Testing Strategy

### Unit Tests
- Test individual algorithm modules
- Test data validation logic
- Test edge cases and error conditions

### Integration Tests
- Test complete layout pipeline
- Test drag interaction scenarios
- Test with various family tree structures

### Performance Tests
- Test with large family trees (100+ nodes)
- Measure layout calculation time
- Test memory usage patterns

## Extension Points

### Custom Layout Algorithms
- Implement `IFamilyTreeLayout` for alternative algorithms
- Plugin architecture for layout modules
- Configuration-driven algorithm selection

### Custom Rendering
- Implement `INodeRenderer` for custom node appearance
- Implement `IConnectionRenderer` for custom connection styles
- Theme support for different visual styles

### Data Source Integration
- Implement `IDataSource` for different data backends
- Support for various genealogy formats (GEDCOM, etc.)
- Real-time data synchronization

## Deployment and Maintenance

### Build Configuration
- .NET 8.0 target framework
- Avalonia 11.0 UI framework
- SQLite for data persistence
- NuGet package management

### Deployment
- Single executable deployment
- Cross-platform support (Windows, macOS, Linux)
- Automatic updates support
- Configuration file management

### Monitoring and Logging
- Structured logging with Serilog
- Performance metrics collection
- Error reporting and analytics
- User feedback collection

## Future Enhancements

### Planned Features
- Export to various formats (PNG, SVG, PDF)
- Print layout optimization
- Advanced search and filtering
- Collaboration features
- Mobile companion app

### Technical Improvements
- GPU-accelerated rendering
- Machine learning for layout optimization
- Real-time collaboration
- Cloud synchronization
- Advanced visualization options

---

This architecture provides a solid foundation for building a robust, maintainable, and extensible family tree layout system that meets all the specified requirements while allowing for future growth and enhancement.
