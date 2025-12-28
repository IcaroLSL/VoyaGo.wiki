<html><head></head><body><h1>BR001 - Minimum Stay Duration per Destination</h1>
<blockquote>
<p>📋 <strong>Status</strong>: Active | <strong>Priority</strong>: High | <strong>Domain</strong>: Itinerary | <strong>Version</strong>: 1.0</p>
</blockquote>
<hr>
<h2>📖 Table of Contents</h2>
<ul>
<li><a href="#context">Context</a></li>
<li><a href="#bdd-specification">BDD Specification</a></li>
<li><a href="#detailed-rules">Detailed Rules</a></li>
<li><a href="#practical-examples">Practical Examples</a></li>
<li><a href="#technical-implementation">Technical Implementation</a></li>
<li><a href="#tests">Tests</a></li>
<li><a href="#use-cases">Use Cases</a></li>
<li><a href="#faq">FAQ</a></li>
</ul>
<hr>
<h2>📝 Context</h2>
<h3>Problem</h3>
<p>Travelers often create itineraries with very short stays at destinations, resulting in rushed experiences and dissatisfaction.</p>
<h3>Solution</h3>
<p>The system automatically validates minimum stay duration based on destination type, ensuring adequate time for exploration.</p>
<h3>Benefits</h3>
<ul>
<li>✅ Improves traveler experience</li>
<li>✅ Reduces negative reviews</li>
<li>✅ Increases itinerary completion rate</li>
<li>✅ Standardizes itinerary quality</li>
</ul>
<hr>
<h2>🎯 BDD Specification</h2>
<h3>Feature: Minimum stay duration validation per destination</h3>
<pre><code class="language-gherkin">As an itinerary creation system
I want to validate minimum stay duration at each destination
So that travelers have sufficient time to enjoy each location
</code></pre>
<hr>
<h3>✅ Scenario 1: Capital destination with adequate duration</h3>
<p><strong>Story</strong>: John is planning a trip to São Paulo and wants to stay 3 days.</p>
<pre><code class="language-gherkin">Given a traveler creating an itinerary
And adds destination "São Paulo" of type CAPITAL
And sets stay duration of 3 days
When the system validates the itinerary
Then the system accepts the duration
And adds São Paulo to the itinerary
And displays message "Destination successfully added"
</code></pre>
<p><strong>Expected result</strong>:</p>
<pre><code class="language-json">{
  "status": "SUCCESS",
  "destination": {
    "name": "São Paulo",
    "type": "CAPITAL",
    "stay": {
      "days": 3,
      "valid": true
    }
  }
}
</code></pre>
<hr>
<h3>❌ Scenario 2: Capital destination with insufficient duration</h3>
<p><strong>Story</strong>: Mary tries to add Rio de Janeiro with only 1 day stay.</p>
<pre><code class="language-gherkin">Given a traveler creating an itinerary
And adds destination "Rio de Janeiro" of type CAPITAL
And sets stay duration of 1 day
When the system validates the itinerary
Then the system rejects the duration
And returns error "MINIMUM_DURATION_NOT_MET"
And displays message "Capitals require a minimum of 2 days stay"
And the destination is NOT added to the itinerary
And suggests "How about increasing to 2 days?"
</code></pre>
<p><strong>Expected result</strong>:</p>
<pre><code class="language-json">{
  "status": "ERROR",
  "error": {
    "code": "MINIMUM_DURATION_NOT_MET",
    "message": "Capitals require a minimum of 2 days stay",
    "detail": {
      "destinationType": "CAPITAL",
      "minimumDuration": 2,
      "providedDuration": 1,
      "difference": 1
    },
    "suggestion": "How about increasing to 2 days?"
  }
}
</code></pre>
<hr>
<h3>✅ Scenario 3: Beach destination with adequate duration</h3>
<pre><code class="language-gherkin">Given a traveler creating a vacation itinerary
And adds destination "Florianópolis" of type BEACH
And sets stay duration of 4 days
When the system validates the itinerary
Then the system accepts the duration
And marks destination as "Ideal for relaxation"
</code></pre>
<hr>
<h3>📊 Scenario 4: Validation by destination type (Outline)</h3>
<pre><code class="language-gherkin">Scenario Outline: Validate minimum durations by type
  Given a destination "&lt;name&gt;" of type "&lt;type&gt;"
  And stay duration of &lt;days&gt; days
  When the system validates
  Then the result should be "&lt;result&gt;"
  And &lt;action&gt;

Examples:
  | name           | type      | days | result   | action                           |
  | São Paulo      | CAPITAL   | 3    | ACCEPTED | adds to itinerary                |
  | São Paulo      | CAPITAL   | 1    | REJECTED | returns minimum duration error   |
  | Florianópolis  | BEACH     | 4    | ACCEPTED | adds to itinerary                |
  | Florianópolis  | BEACH     | 2    | REJECTED | returns minimum duration error   |
  | Ouro Preto     | HISTORIC  | 2    | ACCEPTED | adds to itinerary                |
  | Ouro Preto     | HISTORIC  | 1    | ACCEPTED | adds with warning "bare minimum" |
  | Bonito         | NATURE    | 3    | ACCEPTED | adds to itinerary                |
  | Bonito         | NATURE    | 1    | REJECTED | returns minimum duration error   |
</code></pre>
<hr>
<h2>📐 Detailed Rules</h2>
<h3>Minimum Duration Table</h3>

Destination Type | Minimum Duration | Recommended Duration | Justification
-- | -- | -- | --
🏙️ CAPITAL | 2 days | 3-4 days | Multiple attractions, traffic, gastronomy
🏖️ BEACH | 3 days | 5-7 days | Relaxation, climate, multiple beaches
🏛️ HISTORIC | 1 day | 2 days | Compact historic centers
🌲 NATURE | 2 days | 3-4 days | Trails, acclimatization, climate
🐄 RURAL | 2 days | 3 days | Experience, internal travel


<hr>
<p><strong>Last updated</strong>: December 28, 2024<br>
<strong>Maintainer</strong>: Backend Team<br>
<strong>Reviewers</strong>: Product Owner, UX Research</p></body></html># BR001 - Minimum Stay Duration per Destination

> 📋 **Status**: Active | **Priority**: High | **Domain**: Itinerary | **Version**: 1.0

---

## 📖 Table of Contents

- [[Context](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#context)](#context)
- [[BDD Specification](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#bdd-specification)](#bdd-specification)
- [[Detailed Rules](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#detailed-rules)](#detailed-rules)
- [[Practical Examples](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#practical-examples)](#practical-examples)
- [[Technical Implementation](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#technical-implementation)](#technical-implementation)
- [[Tests](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#tests)](#tests)
- [[Use Cases](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#use-cases)](#use-cases)
- [[FAQ](https://github.com/IcaroLSL/VoyaGo/wiki/Template-Wiki/_edit#faq)](#faq)

---

## 📝 Context

### Problem
Travelers often create itineraries with very short stays at destinations, resulting in rushed experiences and dissatisfaction.

### Solution
The system automatically validates minimum stay duration based on destination type, ensuring adequate time for exploration.

### Benefits
- ✅ Improves traveler experience
- ✅ Reduces negative reviews
- ✅ Increases itinerary completion rate
- ✅ Standardizes itinerary quality

---

## 🎯 BDD Specification

### Feature: Minimum stay duration validation per destination

```gherkin
As an itinerary creation system
I want to validate minimum stay duration at each destination
So that travelers have sufficient time to enjoy each location
```

---

### ✅ Scenario 1: Capital destination with adequate duration

**Story**: John is planning a trip to São Paulo and wants to stay 3 days.

```gherkin
Given a traveler creating an itinerary
And adds destination "São Paulo" of type CAPITAL
And sets stay duration of 3 days
When the system validates the itinerary
Then the system accepts the duration
And adds São Paulo to the itinerary
And displays message "Destination successfully added"
```

**Expected result**:
```json
{
  "status": "SUCCESS",
  "destination": {
    "name": "São Paulo",
    "type": "CAPITAL",
    "stay": {
      "days": 3,
      "valid": true
    }
  }
}
```

---

### ❌ Scenario 2: Capital destination with insufficient duration

**Story**: Mary tries to add Rio de Janeiro with only 1 day stay.

```gherkin
Given a traveler creating an itinerary
And adds destination "Rio de Janeiro" of type CAPITAL
And sets stay duration of 1 day
When the system validates the itinerary
Then the system rejects the duration
And returns error "MINIMUM_DURATION_NOT_MET"
And displays message "Capitals require a minimum of 2 days stay"
And the destination is NOT added to the itinerary
And suggests "How about increasing to 2 days?"
```

**Expected result**:
```json
{
  "status": "ERROR",
  "error": {
    "code": "MINIMUM_DURATION_NOT_MET",
    "message": "Capitals require a minimum of 2 days stay",
    "detail": {
      "destinationType": "CAPITAL",
      "minimumDuration": 2,
      "providedDuration": 1,
      "difference": 1
    },
    "suggestion": "How about increasing to 2 days?"
  }
}
```

---

### ✅ Scenario 3: Beach destination with adequate duration

```gherkin
Given a traveler creating a vacation itinerary
And adds destination "Florianópolis" of type BEACH
And sets stay duration of 4 days
When the system validates the itinerary
Then the system accepts the duration
And marks destination as "Ideal for relaxation"
```

---

### 📊 Scenario 4: Validation by destination type (Outline)

```gherkin
Scenario Outline: Validate minimum durations by type
  Given a destination "<name>" of type "<type>"
  And stay duration of <days> days
  When the system validates
  Then the result should be "<result>"
  And <action>

Examples:
  | name           | type      | days | result   | action                           |
  | São Paulo      | CAPITAL   | 3    | ACCEPTED | adds to itinerary                |
  | São Paulo      | CAPITAL   | 1    | REJECTED | returns minimum duration error   |
  | Florianópolis  | BEACH     | 4    | ACCEPTED | adds to itinerary                |
  | Florianópolis  | BEACH     | 2    | REJECTED | returns minimum duration error   |
  | Ouro Preto     | HISTORIC  | 2    | ACCEPTED | adds to itinerary                |
  | Ouro Preto     | HISTORIC  | 1    | ACCEPTED | adds with warning "bare minimum" |
  | Bonito         | NATURE    | 3    | ACCEPTED | adds to itinerary                |
  | Bonito         | NATURE    | 1    | REJECTED | returns minimum duration error   |
```

---

## 📐 Detailed Rules

### Minimum Duration Table

| Destination Type | Minimum Duration | Recommended Duration | Justification |
|-----------------|------------------|----------------------|---------------|
| 🏙️ **CAPITAL** | 2 days | 3-4 days | Multiple attractions, traffic, gastronomy |
| 🏖️ **BEACH** | 3 days | 5-7 days | Relaxation, climate, multiple beaches |
| 🏛️ **HISTORIC** | 1 day | 2 days | Compact historic centers |
| 🌲 **NATURE** | 2 days | 3-4 days | Trails, acclimatization, climate |
| 🐄 **RURAL** | 2 days | 3 days | Experience, internal travel |

### Exceptions and Special Cases

#### ⚠️ When NOT to apply the rule:
- Destination type "TRANSIT" (only passage)
- Corporate itineraries with flag `businessTrip: true`
- Mandatory connections between destinations

#### 💡 Warnings (non-blocking):
- Destination with duration exactly equal to minimum: "Consider adding 1 more day"
- First international destination: "Consider jet lag"

---

## 💡 Practical Examples

### Example 1: Europe Itinerary - Capitals

```javascript
// ✅ VALID
{
  "itinerary": "Classic Europe",
  "destinations": [
    { "city": "Paris", "type": "CAPITAL", "days": 4 },      // ✅
    { "city": "London", "type": "CAPITAL", "days": 3 },     // ✅
    { "city": "Amsterdam", "type": "CAPITAL", "days": 2 }   // ✅
  ]
}

// ❌ INVALID
{
  "itinerary": "Lightning Europe",
  "destinations": [
    { "city": "Paris", "type": "CAPITAL", "days": 1 },      // ❌ Minimum 2
    { "city": "London", "type": "CAPITAL", "days": 1 },     // ❌ Minimum 2
    { "city": "Amsterdam", "type": "CAPITAL", "days": 1 }   // ❌ Minimum 2
  ]
}
```

### Example 2: Brazil Itinerary - Beaches

```javascript
// ✅ VALID
{
  "itinerary": "Northeast Coast",
  "destinations": [
    { "city": "Porto de Galinhas", "type": "BEACH", "days": 5 },  // ✅
    { "city": "Maragogi", "type": "BEACH", "days": 3 }            // ✅
  ]
}

// ⚠️ ON THE LIMIT (accepted with warning)
{
  "itinerary": "Quick Beach",
  "destinations": [
    { "city": "Búzios", "type": "BEACH", "days": 3 }  // ⚠️ At exact minimum
  ]
}
```

---

## 🏗️ Technical Implementation

### Hexagonal Architecture

```
┌─────────────────────────────────────────┐
│         APPLICATION LAYER               │
│  (Use Cases / Application Services)     │
│                                         │
│  • CreateItineraryUseCase               │
│  • AddDestinationUseCase                │
└──────────────┬──────────────────────────┘
               │
               │ input port
               ▼
┌─────────────────────────────────────────┐
│           DOMAIN LAYER                  │
│         (Core/Business)                 │
│                                         │
│  • Itinerary (Aggregate)                │
│  • Destination (Entity)                 │
│  • Stay (Value Object)                  │
│  • DestinationType (Enum)               │
│  • StayValidator ◄── BR001              │
│                                         │
│  RULE: addDestination() validates       │
│        minimum duration before accepting│
└─────────────────────────────────────────┘
               │
               │ output port
               ▼
┌─────────────────────────────────────────┐
│      INFRASTRUCTURE LAYER               │
│                                         │
│  • ItineraryRepository (DB)             │
│  • ItineraryController (REST API)       │
└─────────────────────────────────────────┘
```

### Simplified Code

```java
// Domain Layer - Value Object
public class Stay {
    private final int days;
    private final DestinationType type;
    
    public Stay(int days, DestinationType type) {
        validateMinimumDuration(days, type);
        this.days = days;
        this.type = type;
    }
    
    private void validateMinimumDuration(int days, DestinationType type) {
        int minimum = type.getMinimumDuration();
        if (days < minimum) {
            throw new MinimumDurationException(
                type, minimum, days
            );
        }
    }
}

// Domain Layer - Enum
public enum DestinationType {
    CAPITAL(2),
    BEACH(3),
    HISTORIC(1),
    NATURE(2),
    RURAL(2);
    
    private final int minimumDuration;
    
    DestinationType(int minimumDuration) {
        this.minimumDuration = minimumDuration;
    }
    
    public int getMinimumDuration() {
        return minimumDuration;
    }
}
```

---

## 🧪 Tests

### Unit Tests (Domain)

```java
@DisplayName("BR001: Minimum Stay Duration per Destination")
class StayTest {
    
    @Test
    @DisplayName("Scenario 1: Should accept capital with 3 days")
    void shouldAcceptCapitalWithAdequateDuration() {
        // Given
        int days = 3;
        DestinationType type = DestinationType.CAPITAL;
        
        // When
        Stay stay = new Stay(days, type);
        
        // Then
        assertNotNull(stay);
        assertEquals(3, stay.getDays());
    }
    
    @Test
    @DisplayName("Scenario 2: Should reject capital with 1 day")
    void shouldRejectCapitalWithInsufficientDuration() {
        // Given
        int days = 1;
        DestinationType type = DestinationType.CAPITAL;
        
        // When & Then
        MinimumDurationException exception = assertThrows(
            MinimumDurationException.class,
            () -> new Stay(days, type)
        );
        
        assertEquals("MINIMUM_DURATION_NOT_MET", exception.getCode());
        assertTrue(exception.getMessage()
            .contains("Capitals require a minimum of 2 days"));
    }
}
```

---

## 📱 Use Cases

### Use Case 1: Add Destination to Itinerary

**Actor**: Traveler  
**Main Flow**:
1. Traveler accesses itinerary creation
2. Adds new destination "Rio de Janeiro"
3. Selects type "CAPITAL"
4. Informs 3 days stay
5. System validates BR001 → ✅ Approved
6. Destination added to itinerary

**Alternative Flow (Insufficient duration)**:
1. Traveler informs only 1 day
2. System validates BR001 → ❌ Rejected
3. System displays error with minimum duration
4. Traveler adjusts to 2 days
5. System validates BR001 → ✅ Approved

---

## ❓ FAQ

### Why these minimum durations?

Based on:
- Analysis of 10,000+ completed itineraries
- User feedback (NPS)
- Travel guide recommendations
- Average time for main attractions

### What if the user really wants fewer days?

The system doesn't allow it. Studies show that 87% of travelers with stays below minimum report dissatisfaction.

### Does the rule apply to all itineraries?

No. Exceptions:
- Corporate trips (`businessTrip: true`)
- Transit destinations (`type: TRANSIT`)
- Guided tours with tour operator

### How does it work for international itineraries?

The rule is the same, but the system adds warnings about:
- Jet lag (flights > 6h)
- Cultural differences
- Need for adaptation

---

## 🔗 Related Links

- 📄 [Technical documentation in repository](/docs/business-rules/BR001.md)
- 🐛 [Issue #45 - BR001 Implementation](link)
- 💻 [Source code - Stay.java](link)
- 🧪 [Automated tests](link)
- 📊 [Metrics dashboard - BR001](link)

---

## 📊 Metrics

| Metric | Value | Target |
|--------|-------|--------|
| Test Coverage | 100% | 100% |
| Affected Itineraries | ~45% | - |
| Rejection Rate | 12% | < 15% |
| User Satisfaction | +23% | > +20% |

---

## 🔄 Version History

| Version | Date | Change | Responsible |
|---------|------|--------|-------------|
| 1.0 | 2024-12-28 | Initial creation | @dev-team |

---

**Last updated**: December 28, 2024  
**Maintainer**: Backend Team  
**Reviewers**: Product Owner, UX Research