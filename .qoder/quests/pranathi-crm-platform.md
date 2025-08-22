# Pranathi's CRM Platform - Technical Design Document

## Overview

Pranathi's CRM is a comprehensive, in-house customer relationship management platform designed to replace costly third-party solutions. The system integrates sales, marketing, support, and reporting capabilities with AI-driven automation, ensuring scalability and seamless integration with existing business systems.

### Key Objectives
- Replace expensive third-party CRM solutions
- Integrate sales, marketing, support, and reporting capabilities
- Support AI-driven automation
- Ensure scalability and seamless business system integration
- Provide role-based access control and departmental management

### Technology Stack
- **Frontend**: React with Bootstrap CSS
- **Backend**: Supabase (Database + Auth + Realtime + REST API)
- **Routing**: React Router
- **State Management**: React Hooks
- **Data Fetching**: Supabase JS SDK
- **Integrations**: External APIs for credit checks, social media, and calendars

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[React Components]
        B[Bootstrap UI]
        C[React Router]
        D[State Management]
    end
    
    subgraph "Backend Services"
        E[Supabase Auth]
        F[Supabase Database]
        G[Supabase Realtime]
        H[REST API]
    end
    
    subgraph "External Integrations"
        I[Credit Check APIs]
        J[Social Media APIs]
        K[Calendar APIs]
    end
    
    A --> E
    A --> F
    A --> G
    A --> H
    H --> I
    H --> J
    H --> K
```

### Component Architecture

```mermaid
graph TD
    subgraph "Core Components"
        A[App.js - Main Router]
        B[Dashboard - Main View]
        C[Sidebar Navigation]
        D[Header Component]
    end
    
    subgraph "Feature Modules"
        E[Authentication Module]
        F[Contacts Module]
        G[Companies Module]
        H[Sales Hub]
        I[Marketing Hub]
        J[Service Hub]
        K[Reports Module]
        L[Settings Module]
    end
    
    subgraph "Shared Components"
        M[DataTable Component]
        N[Modal Component]
        O[Form Components]
        P[Search/Filter]
        Q[Charts/Visualizations]
    end
    
    A --> B
    A --> C
    A --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    B --> J
    B --> K
    B --> L
    
    E --> O
    F --> M
    F --> N
    F --> P
    G --> M
    H --> M
    I --> Q
    J --> M
    K --> Q
```

## Data Models & Database Schema

### Core Entity Relationships

```mermaid
erDiagram
    users ||--o{ contacts : manages
    users ||--o{ leads : handles
    users ||--o{ tickets : assigned
    companies ||--o{ contacts : employs
    contacts ||--o{ leads : generates
    leads ||--o{ deals : converts
    campaigns ||--o{ offers : contains
    campaigns ||--o{ leads : generates
    
    users {
        uuid id PK
        string first_name
        string last_name
        string email
        string password_hash
        uuid role_id FK
        uuid department_id FK
        string status
        timestamp last_login
        timestamp created_at
        timestamp updated_at
    }
    
    companies {
        uuid id PK
        string name
        string industry
        string website
        text description
        decimal revenue
        string credit_status
        string segment
        timestamp created_at
        timestamp updated_at
    }
    
    contacts {
        uuid id PK
        string first_name
        string last_name
        string email
        string phone
        uuid company_id FK
        text notes
        string status
        timestamp last_contacted_at
        timestamp created_at
        timestamp updated_at
    }
    
    leads {
        uuid id PK
        string first_name
        string last_name
        string email
        string phone
        string source
        string product_interest
        string status
        uuid assigned_user_id FK
        integer qualification_score
        timestamp created_at
        timestamp updated_at
    }
    
    deals {
        uuid id PK
        uuid lead_id FK
        uuid customer_id FK
        decimal deal_value
        string stage
        date close_date
        timestamp created_at
        timestamp updated_at
    }
```

### Authentication & User Management Schema

```mermaid
erDiagram
    users ||--|| roles : has
    users ||--|| departments : belongs_to
    roles ||--o{ permissions : contains
    
    roles {
        uuid id PK
        string role_name
        jsonb permissions
        timestamp created_at
        timestamp updated_at
    }
    
    departments {
        uuid id PK
        string department_name
        jsonb users_array
        timestamp created_at
        timestamp updated_at
    }
    
    permissions {
        uuid id PK
        string permission_name
        string resource
        string action
        timestamp created_at
    }
```

## Component Hierarchy

### Main Application Structure

```mermaid
graph TD
    A[App.js] --> B[AuthProvider]
    B --> C[Router]
    C --> D[Layout]
    D --> E[Header]
    D --> F[Sidebar]
    D --> G[MainContent]
    
    G --> H[Dashboard]
    G --> I[ContactsModule]
    G --> J[CompaniesModule]
    G --> K[SalesHub]
    G --> L[MarketingHub]
    G --> M[ServiceHub]
    G --> N[ReportsModule]
    G --> O[SettingsModule]
    
    I --> P[ContactsList]
    I --> Q[ContactForm]
    I --> R[ContactDetail]
    
    K --> S[LeadsManagement]
    K --> T[DealsManagement]
    K --> U[QueueAssignment]
    
    M --> V[CampaignManagement]
    M --> W[OffersManagement]
    
    M --> X[TicketManagement]
    M --> Y[CaseResolution]
```

## Routing & Navigation

### Route Structure

| Route | Component | Access Level | Description |
|-------|-----------|--------------|-------------|
| `/` | Dashboard | All Users | Main dashboard view |
| `/login` | LoginForm | Public | User authentication |
| `/contacts` | ContactsList | Sales, Support | Contact management |
| `/contacts/new` | ContactForm | Sales, Support | Create new contact |
| `/contacts/:id` | ContactDetail | Sales, Support | View/edit contact |
| `/companies` | CompaniesList | Sales, Management | Company management |
| `/companies/:id` | CompanyDetail | Sales, Management | Company profile |
| `/sales/leads` | LeadsManagement | Sales | Lead management |
| `/sales/deals` | DealsManagement | Sales | Deal pipeline |
| `/marketing/campaigns` | CampaignList | Marketing | Campaign management |
| `/marketing/offers` | OffersList | Marketing | Offers management |
| `/service/tickets` | TicketsList | Support | Service tickets |
| `/reports` | ReportsModule | Management | Analytics & reports |
| `/settings` | SettingsModule | Admin | System configuration |

### Navigation Menu Structure

```mermaid
graph TD
    A[Main Navigation] --> B[Dashboard]
    A --> C[Contacts]
    A --> D[Companies]
    A --> E[Sales Hub]
    A --> F[Marketing Hub]
    A --> G[Service Hub]
    A --> H[Reports]
    A --> I[Settings]
    
    E --> J[Leads]
    E --> K[Deals]
    E --> L[Queue Management]
    
    F --> M[Campaigns]
    F --> N[Offers]
    
    G --> O[Tickets]
    G --> P[Case Management]
    
    H --> Q[Sales Reports]
    H --> R[Marketing Reports]
    H --> S[Service Reports]
    
    I --> T[Users]
    I --> U[Roles & Permissions]
    I --> V[Departments]
    I --> W[Product Mapping]
```

## Feature Architecture

### Sales Hub Architecture

```mermaid
flowchart TD
    A[Lead Submission] --> B[Queue Assignment]
    B --> C[Self-Assignment]
    C --> D[Lead Qualification]
    D --> E{Qualification Result}
    E -->|Qualified| F[Deal Creation]
    E -->|Not Qualified| G[Re-assignment]
    F --> H[Deal Management]
    H --> I[Pipeline Tracking]
    G --> C
    
    subgraph "Lead States"
        J[New]
        K[Assigned]
        L[Qualified]
        M[Converted]
        N[Lost]
    end
```

### Marketing Hub Workflow

```mermaid
flowchart TD
    A[Campaign Creation] --> B[Offer Management]
    B --> C[Campaign Execution]
    C --> D[Lead Generation]
    D --> E[Performance Tracking]
    E --> F[ROI Analysis]
    
    subgraph "Campaign Types"
        G[Email Campaign]
        H[Social Media]
        I[Event Marketing]
    end
    
    A --> G
    A --> H
    A --> I
```

### Service Hub Process Flow

```mermaid
flowchart TD
    A[Ticket Creation] --> B[Auto-Assignment]
    B --> C[Ticket Processing]
    C --> D{Resolution Status}
    D -->|Resolved| E[Case Closure]
    D -->|Needs Escalation| F[Re-assignment]
    D -->|Return to Customer| G[Customer Feedback]
    F --> C
    G --> H[Satisfaction Survey]
    E --> H
```

## State Management Strategy

### Global State Structure

```javascript
// Global App State
{
  auth: {
    user: User | null,
    isAuthenticated: boolean,
    role: string,
    permissions: string[]
  },
  dashboard: {
    metrics: DashboardMetrics,
    recentActivities: Activity[]
  },
  contacts: {
    list: Contact[],
    selectedContact: Contact | null,
    filters: FilterState
  },
  companies: {
    list: Company[],
    selectedCompany: Company | null
  },
  leads: {
    list: Lead[],
    assignmentQueue: AssignmentQueue[]
  },
  tickets: {
    list: Ticket[],
    myTickets: Ticket[]
  },
  ui: {
    sidebarCollapsed: boolean,
    activeModal: string | null,
    loading: boolean
  }
}
```

### State Management Hooks

| Hook | Purpose | Scope |
|------|---------|-------|
| `useAuth()` | Authentication state | Global |
| `useContacts()` | Contact management | Contacts module |
| `useLeads()` | Lead management | Sales hub |
| `useTickets()` | Ticket management | Service hub |
| `useDashboard()` | Dashboard metrics | Dashboard |
| `useRealtime()` | Real-time updates | Global |

## API Integration Layer

### Supabase Integration

```mermaid
graph TD
    A[React Components] --> B[Custom Hooks]
    B --> C[Supabase Client]
    C --> D[Auth Service]
    C --> E[Database Service]
    C --> F[Realtime Service]
    
    subgraph "API Services"
        G[ContactsAPI]
        H[LeadsAPI]
        I[CompaniesAPI]
        J[TicketsAPI]
        K[ReportsAPI]
    end
    
    B --> G
    B --> H
    B --> I
    B --> J
    B --> K
```

### API Service Architecture

```javascript
// Example API Service Structure
class ContactsAPI {
  // CRUD Operations
  async getContacts(filters, pagination)
  async getContact(id)
  async createContact(contactData)
  async updateContact(id, updates)
  async deleteContact(id)
  
  // Business Logic
  async searchContacts(query)
  async getContactHistory(id)
  async linkToCompany(contactId, companyId)
}
```

## Styling Strategy

### Design System

#### Color Palette
- **Primary**: rgb(26, 42, 128)
- **Secondary**: rgb(59, 56, 160)
- **Accent**: rgb(122, 133, 193)
- **Light**: rgb(178, 176, 232)

#### Component Styling Approach
- Bootstrap CSS framework for responsive grid and utilities
- Custom CSS modules for component-specific styling
- Consistent spacing using Bootstrap spacing utilities
- Mobile-first responsive design

### UI Component Standards

| Component Type | Bootstrap Classes | Custom Styling |
|----------------|-------------------|----------------|
| Navigation | `navbar`, `nav-pills` | Custom brand colors |
| Tables | `table`, `table-responsive` | Custom row hover effects |
| Forms | `form-control`, `form-group` | Custom validation states |
| Buttons | `btn`, `btn-primary` | Brand color variants |
| Cards | `card`, `card-body` | Custom shadows and borders |
| Modals | `modal`, `modal-dialog` | Custom animations |

## Testing Strategy

### Unit Testing Approach

```mermaid
graph TD
    A[Component Tests] --> B[Jest + React Testing Library]
    C[API Service Tests] --> D[Mock Supabase Client]
    E[Hook Tests] --> F[React Hooks Testing Library]
    G[Integration Tests] --> H[Full Component Trees]
    
    subgraph "Test Categories"
        I[Authentication Tests]
        J[CRUD Operation Tests]
        K[Form Validation Tests]
        L[Permission Tests]
        M[Real-time Update Tests]
    end
```

### Testing Structure

| Test Type | Tools | Coverage |
|-----------|-------|----------|
| Unit Tests | Jest, React Testing Library | Individual components |
| Integration Tests | Jest, Mock Service Worker | API interactions |
| E2E Tests | Cypress (optional) | Critical user flows |
| Accessibility Tests | Jest-axe | WCAG compliance |

### Test Implementation Examples

```javascript
// Component Test Example
describe('ContactForm', () => {
  test('should submit valid contact data', async () => {
    // Test implementation
  });
  
  test('should display validation errors', async () => {
    // Test implementation
  });
});

// API Service Test Example
describe('ContactsAPI', () => {
  test('should fetch contacts with filters', async () => {
    // Mock Supabase response
    // Assert correct API call
  });
});

## Business Logic Layer

### Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Auth Component
    participant S as Supabase Auth
    participant D as Database
    
    U->>A: Login Request
    A->>S: Authenticate
    S->>A: JWT Token
    A->>D: Fetch User Role & Permissions
    D->>A: Role Data
    A->>U: Authenticated Session
```

### Lead Management Business Logic

#### Lead Qualification Process

```mermaid
flowchart TD
    A[New Lead] --> B[Auto-Scoring]
    B --> C{Score >= Threshold?}
    C -->|Yes| D[Mark as Qualified]
    C -->|No| E[Assign to Qualification Team]
    D --> F[Assign to Sales Rep]
    E --> G[Manual Review]
    G --> H{Manual Decision}
    H -->|Qualified| D
    H -->|Disqualified| I[Mark as Lost]
    F --> J[Deal Creation]
    I --> K[Archive Lead]
```

#### Lead Assignment Algorithm

```javascript
// Lead Assignment Business Logic
class LeadAssignmentService {
  async assignLead(leadId, assignmentType) {
    switch(assignmentType) {
      case 'ROUND_ROBIN':
        return await this.roundRobinAssignment(leadId);
      case 'SKILL_BASED':
        return await this.skillBasedAssignment(leadId);
      case 'WORKLOAD_BASED':
        return await this.workloadBasedAssignment(leadId);
      default:
        return await this.defaultAssignment(leadId);
    }
  }
  
  async roundRobinAssignment(leadId) {
    // Get next available sales rep in rotation
    // Update assignment counter
    // Assign lead to selected rep
  }
}
```

### Customer 360 View Business Logic

```mermaid
graph TD
    A[Customer ID] --> B[Contact Data]
    A --> C[Company Data]
    A --> D[Interaction History]
    A --> E[Deal History]
    A --> F[Support Cases]
    A --> G[Campaign Responses]
    
    B --> H[360 View Aggregator]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    
    H --> I[Customer Score]
    H --> J[Lifecycle Stage]
    H --> K[Health Score]
    H --> L[Lifetime Value]
```

### Ticket Management Workflow

#### Auto-Assignment Logic

```mermaid
flowchart TD
    A[New Ticket] --> B[Categorize by Type]
    B --> C{Priority Level}
    C -->|High| D[Assign to Senior Agent]
    C -->|Medium| E[Round Robin Assignment]
    C -->|Low| F[Queue Assignment]
    
    D --> G[Send Notification]
    E --> G
    F --> H[Wait in Queue]
    
    G --> I[SLA Timer Start]
    H --> I
```

## Security & Permissions

### Role-Based Access Control (RBAC)

```mermaid
graph TD
    A[User] --> B[Role]
    B --> C[Permissions]
    C --> D[Resources]
    
    subgraph "Roles"
        E[Admin]
        F[Sales Manager]
        G[Sales Rep]
        H[Marketing Manager]
        I[Support Agent]
        J[Support Manager]
    end
    
    subgraph "Permissions"
        K[CREATE]
        L[READ]
        M[UPDATE]
        N[DELETE]
        O[ASSIGN]
        P[APPROVE]
    end
    
    subgraph "Resources"
        Q[Contacts]
        R[Companies]
        S[Leads]
        T[Deals]
        U[Tickets]
        V[Reports]
        W[Settings]
    end
```

### Permission Matrix

| Role | Contacts | Companies | Leads | Deals | Tickets | Reports | Settings |
|------|----------|-----------|-------|-------|---------|---------|----------|
| Admin | CRUD | CRUD | CRUD | CRUD | CRUD | READ | CRUD |
| Sales Manager | CRUD | CRUD | CRUD | CRUD | READ | READ | READ |
| Sales Rep | CRUD | READ | CRU* | CRU* | CREATE | READ | - |
| Marketing Manager | READ | READ | READ | READ | - | READ | READ |
| Support Manager | READ | READ | - | - | CRUD | READ | READ |
| Support Agent | READ | READ | - | - | CRU* | - | - |

*Limited to own records or assigned records

### Data Security Measures

```mermaid
graph TD
    A[Client Request] --> B[JWT Validation]
    B --> C[Role Verification]
    C --> D[Resource Permission Check]
    D --> E[Row Level Security]
    E --> F[Data Encryption]
    F --> G[Audit Logging]
    G --> H[Response]
```

#### Supabase Row Level Security (RLS) Policies

```sql
-- Example RLS Policy for Contacts
CREATE POLICY "Users can view contacts based on role" ON contacts
  FOR SELECT USING (
    CASE 
      WHEN auth.jwt() ->> 'role' = 'admin' THEN true
      WHEN auth.jwt() ->> 'role' = 'sales_manager' THEN true
      WHEN auth.jwt() ->> 'role' = 'sales_rep' THEN 
        assigned_user_id = auth.uid() OR created_by = auth.uid()
      ELSE false
    END
  );
```

## Performance & Scalability

### Database Optimization

#### Indexing Strategy

```sql
-- Performance Indexes
CREATE INDEX idx_contacts_email ON contacts(email);
CREATE INDEX idx_contacts_company ON contacts(company_id);
CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_assigned_user ON leads(assigned_user_id);
CREATE INDEX idx_tickets_status_priority ON tickets(status, priority);
CREATE INDEX idx_deals_stage_close_date ON deals(stage, close_date);
```

#### Query Optimization Patterns

```javascript
// Optimized Contact Search with Pagination
const searchContacts = async (query, page = 1, limit = 20) => {
  const { data, error } = await supabase
    .from('contacts')
    .select(`
      id, first_name, last_name, email, phone, status,
      companies(name, industry)
    `)
    .or(`first_name.ilike.%${query}%,last_name.ilike.%${query}%,email.ilike.%${query}%`)
    .range((page - 1) * limit, page * limit - 1)
    .order('created_at', { ascending: false });
    
  return { data, error };
};
```

### Caching Strategy

```mermaid
graph TD
    A[User Request] --> B{Cache Hit?}
    B -->|Yes| C[Return Cached Data]
    B -->|No| D[Fetch from Supabase]
    D --> E[Update Cache]
    E --> F[Return Fresh Data]
    
    subgraph "Cache Layers"
        G[Browser Cache]
        H[React Query Cache]
        I[Supabase Edge Cache]
    end
```

### Real-time Updates Architecture

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant U2 as User 2
    participant S as Supabase Realtime
    participant D as Database
    
    U1->>D: Update Lead Status
    D->>S: Trigger Change Event
    S->>U2: Broadcast Update
    U2->>U2: Update UI State
```

## Implementation Specifics

### Environment Configuration

```javascript
// Environment Variables
const config = {
  supabase: {
    url: process.env.REACT_APP_SUPABASE_URL,
    anonKey: process.env.REACT_APP_SUPABASE_ANON_KEY
  },
  app: {
    name: "Pranathi's CRM",
    version: "1.0.0",
    environment: process.env.NODE_ENV
  },
  features: {
    realtime: true,
    notifications: true,
    analytics: true
  }
};
```

### Error Handling Strategy

```javascript
// Global Error Handler
class ErrorHandler {
  static handle(error, context) {
    // Log error
    console.error(`Error in ${context}:`, error);
    
    // Categorize error
    if (error.code === 'PGRST116') {
      return 'Record not found';
    } else if (error.code === '23505') {
      return 'Duplicate entry detected';
    } else if (error.message.includes('JWT')) {
      return 'Authentication required';
    }
    
    return 'An unexpected error occurred';
  }
}
```

### Form Validation Schema

```javascript
// Contact Form Validation
const contactValidationSchema = {
  first_name: {
    required: true,
    minLength: 2,
    maxLength: 50
  },
  last_name: {
    required: true,
    minLength: 2,
    maxLength: 50
  },
  email: {
    required: true,
    pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
    unique: true // Check against database
  },
  phone: {
    required: false,
    pattern: /^[\+]?[0-9\s\-\(\)]{10,}$/
  },
  company_id: {
    required: false,
    exists: true // Validate company exists
  }
};
```

### API Response Standardization

```javascript
// Standardized API Response Format
const ApiResponse = {
  success: (data, message = 'Success') => ({
    success: true,
    data,
    message,
    timestamp: new Date().toISOString()
  }),
  
  error: (error, message = 'Error occurred') => ({
    success: false,
    error: error.message || error,
    message,
    timestamp: new Date().toISOString()
  })
};
```

## Integration Points

### External API Integrations

```mermaid
graph TD
    A[CRM System] --> B[Credit Check API]
    A --> C[Social Media APIs]
    A --> D[Calendar APIs]
    A --> E[Email Service API]
    A --> F[SMS Gateway API]
    
    subgraph "Integration Layer"
        G[API Client]
        H[Retry Logic]
        I[Rate Limiting]
        J[Error Handling]
    end
    
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G
```

### Webhook Implementation

```javascript
// Webhook Handler for External Integrations
class WebhookHandler {
  static async handleLeadWebhook(payload) {
    try {
      // Validate webhook signature
      const isValid = this.validateSignature(payload);
      if (!isValid) throw new Error('Invalid webhook signature');
      
      // Process lead data
      const leadData = this.transformLeadData(payload.data);
      
      // Save to database
      const { data, error } = await supabase
        .from('leads')
        .insert(leadData);
        
      if (error) throw error;
      
      // Trigger assignment workflow
      await LeadAssignmentService.assignLead(data.id);
      
      return ApiResponse.success(data, 'Lead processed successfully');
    } catch (error) {
      return ApiResponse.error(error, 'Failed to process lead webhook');
    }
  }
}
```

## Monitoring & Analytics

### Application Metrics

```mermaid
graph TD
    A[User Actions] --> B[Event Tracking]
    B --> C[Performance Metrics]
    B --> D[Business Metrics]
    B --> E[Error Tracking]
    
    C --> F[Page Load Times]
    C --> G[API Response Times]
    C --> H[Database Query Performance]
    
    D --> I[Conversion Rates]
    D --> J[User Engagement]
    D --> K[Feature Usage]
    
    E --> L[Error Rates]
    E --> M[Failed Requests]
    E --> N[User Experience Issues]
```

### Health Check Implementation

```javascript
// System Health Monitor
class HealthMonitor {
  static async checkSystemHealth() {
    const checks = {
      database: await this.checkDatabase(),
      authentication: await this.checkAuth(),
      externalAPIs: await this.checkExternalAPIs(),
      realtime: await this.checkRealtime()
    };
    
    const isHealthy = Object.values(checks).every(check => check.status === 'healthy');
    
    return {
      status: isHealthy ? 'healthy' : 'degraded',
      checks,
      timestamp: new Date().toISOString()
    };
  }
}
```
```