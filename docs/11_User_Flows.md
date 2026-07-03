# User Flows

**Version:** 1.0.0
**Author:** VibeFit Product & Design Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Document end-to-end user journeys through VibeFit's core features, providing engineering and design with complete flow logic including decision points and edge cases.

---

## 1. Onboarding & First-Session Flow

```mermaid
flowchart TD
    Start([App Opened - New User]) --> SignUp[Sign Up<br/>Email/Phone/Social]
    SignUp --> Verify{Verification<br/>Required?}
    Verify -->|Yes| VerifyStep[Verify Email/OTP]
    Verify -->|No| Quiz
    VerifyStep --> Quiz[Style Quiz<br/>12-18 questions]
    Quiz --> QuizComplete{Completed or<br/>Skipped?}
    QuizComplete --> OptionalAnalysis[Offer Color & Body Analysis<br/>marked optional]
    OptionalAnalysis --> AnalysisChoice{User Opts In?}
    AnalysisChoice -->|Yes| RunAnalysis[Capture Selfie/Measurements<br/>Run Analysis]
    AnalysisChoice -->|No| AvatarStep
    RunAnalysis --> AvatarStep[Avatar Creation<br/>Photo/Measurement/Manual]
    AvatarStep --> AvatarChoice{User Completes<br/>Now?}
    AvatarChoice -->|Yes| GenerateAvatar[Generate Avatar]
    AvatarChoice -->|Defer| PlaceholderAvatar[Use Placeholder Avatar]
    GenerateAvatar --> FirstReco
    PlaceholderAvatar --> FirstReco[Show First Personalized<br/>Recommendation - Catalog Based]
    FirstReco --> WardrobePrompt[Prompt: Add First Wardrobe Item]
    WardrobePrompt --> Home([Land on Home Screen])
```

**Edge cases:**
- User abandons mid-quiz → state persisted 7 days; resumed on next open (`FR-QUIZ-005`).
- Photo-based analysis fails quality check → retry guidance shown before falling back to manual/measurement input.
- User skips Avatar entirely → Try-On features show an inline prompt to complete avatar setup when first accessed.

---

## 2. Wardrobe Item Upload Flow

```mermaid
flowchart TD
    Start([User taps Add Item]) --> Source{Capture Method}
    Source -->|Camera| Camera[Take Photo]
    Source -->|Library| Library[Select from Library]
    Camera --> Upload[Upload Image]
    Library --> Upload
    Upload --> Processing[Status: Processing<br/>Vision Pipeline Runs]
    Processing --> Confidence{Tagging<br/>Confidence}
    Confidence -->|High| AutoTagged[Auto-tagged: category,<br/>color, pattern, material]
    Confidence -->|Low| NeedsReview[Status: Needs Review<br/>Minimal tags pre-filled]
    AutoTagged --> ReviewScreen[Item Review Screen<br/>Editable Tags]
    NeedsReview --> ReviewScreen
    ReviewScreen --> UserEdits{User Edits Tags?}
    UserEdits -->|Yes| SaveCorrections[Save + Log Correction<br/>as Training Feedback]
    UserEdits -->|No| Confirm
    SaveCorrections --> Confirm[Confirm & Save to Wardrobe]
    Confirm --> Indexed[Item Indexed:<br/>Embeddings Generated,<br/>Available for Recommendations]
    Indexed --> End([Item Visible in Wardrobe Grid])
```

---

## 3. Daily Outfit Suggestion Flow

```mermaid
flowchart TD
    Start([User Opens Home / Scheduled Time]) --> LocationCheck{Location<br/>Permission Granted?}
    LocationCheck -->|Yes| FetchWeather[Fetch Current Weather]
    LocationCheck -->|No| ManualWeather[Use Manually Set / Skip Weather Context]
    FetchWeather --> BuildContext
    ManualWeather --> BuildContext[Build Recommendation Context:<br/>Wardrobe + Style Profile + Weather + Calendar]
    BuildContext --> Generate[Generate 3-5 Ranked Outfits]
    Generate --> Display[Display Cards with Rationale]
    Display --> UserAction{User Action}
    UserAction -->|Accept| SaveLook[Save as Today's Look]
    UserAction -->|Reject| AskReason[Optional: Capture Rejection Reason]
    UserAction -->|Shuffle| Regenerate[Regenerate - Lock Selected Items]
    AskReason --> Generate
    Regenerate --> Generate
    SaveLook --> LogFeedback[Log Acceptance Event<br/>-> Personalization Pipeline]
    LogFeedback --> End([Look Available for the Day])
```

---

## 4. Virtual Try-On Flow

```mermaid
flowchart TD
    Start([User taps Try On<br/>from Wardrobe/Reco/Marketplace]) --> AvatarCheck{Avatar<br/>Exists?}
    AvatarCheck -->|No| PromptAvatar[Prompt to Create Avatar]
    PromptAvatar --> AvatarFlow[Avatar Creation Flow]
    AvatarFlow --> RenderRequest
    AvatarCheck -->|Yes| RenderRequest[Submit Try-On Render Request]
    RenderRequest --> ImageCheck{Sufficient<br/>Garment Imagery?}
    ImageCheck -->|Yes| GenRender[Tier 1: Fast Compositing Render]
    ImageCheck -->|No| FlatOverlay[Fallback: 2D Flat-lay Overlay]
    GenRender --> ShowResult[Display Result<br/>with Rotate/Zoom]
    FlatOverlay --> ShowResult
    ShowResult --> Enhance{User Requests<br/>Enhanced Render?}
    Enhance -->|Yes| Tier2[Tier 2: High-Fidelity<br/>Generative Render, ~8-15s]
    Enhance -->|No| PostActions
    Tier2 --> PostActions[Save to Looks / Share / Rate]
    PostActions --> End([Session Complete])
```

---

## 5. AI Personal Stylist Chat Flow

```mermaid
sequenceDiagram
    actor User
    participant App
    participant ChatService
    participant Tools as Wardrobe/Reco/TryOn Tools

    User->>App: Opens Stylist Chat
    App->>ChatService: Load/Create conversation
    User->>App: "What should I wear to a rooftop dinner?"
    App->>ChatService: Send message
    ChatService->>Tools: Query occasion context + wardrobe + weather
    Tools-->>ChatService: Candidate outfits
    ChatService-->>App: Streamed response + inline outfit cards
    App-->>User: Renders reply
    User->>App: "Make it warmer, it might be chilly"
    App->>ChatService: Send follow-up (context-aware)
    ChatService->>Tools: Re-query with layering constraint
    Tools-->>ChatService: Updated candidates
    ChatService-->>App: Updated response
    App-->>User: Renders updated reply
    User->>App: Taps suggested outfit -> "Save this look"
    App->>ChatService: Trigger save-look action
    ChatService-->>App: Confirmation
```

---

## 6. Travel Packing Assistant Flow

```mermaid
flowchart TD
    Start([User taps Plan a Trip]) --> Input[Enter Destination, Dates, Trip Type]
    Input --> FetchClimate[Fetch Destination Weather/Climate Norms]
    FetchClimate --> GeneratePlan[Generate Day-by-Day Outfit Plan<br/>from Wardrobe - Capsule Logic]
    GeneratePlan --> Review[User Reviews Plan]
    Review --> Adjust{User Adjusts<br/>Any Day?}
    Adjust -->|Yes| SwapItem[Swap/Lock Items per Day]
    SwapItem --> Review
    Adjust -->|No| BuildList[Build Deduplicated Packing Checklist]
    BuildList --> ShowChecklist[Display Checklist<br/>+ Export/Share Option]
    ShowChecklist --> End([Trip Plan Saved])
```

---

## 7. Marketplace Purchase Flow

```mermaid
flowchart TD
    Start([User Discovers Listing<br/>via Feed/Search/Marketplace]) --> View[View Listing Detail]
    View --> TryOnOption{Try-On<br/>Eligible?}
    TryOnOption -->|Yes| TryOn[Optional: Virtual Try-On]
    TryOnOption -->|No| SizeSelect
    TryOn --> SizeSelect[Select Size]
    SizeSelect --> AddCart[Add to Cart]
    AddCart --> MoreShopping{Continue<br/>Shopping?}
    MoreShopping -->|Yes| View
    MoreShopping -->|No| Checkout[Checkout: Shipping + Payment]
    Checkout --> PaymentProcess[Process Payment<br/>via Payment Processor]
    PaymentProcess --> PaymentResult{Success?}
    PaymentResult -->|Yes| OrderConfirmed[Order Confirmed<br/>Notify Buyer + Seller]
    PaymentResult -->|No| PaymentFailed[Show Error, Retry Payment]
    PaymentFailed --> Checkout
    OrderConfirmed --> Fulfillment[Seller Fulfillment<br/>-> Shipped -> Delivered]
    Fulfillment --> End([Order Complete])
```

---

## 8. Designer Onboarding Flow (Marketplace)

```mermaid
flowchart TD
    Start([User applies as Designer]) --> Application[Submit Brand Profile,<br/>Portfolio, Verification Docs]
    Application --> Review[Curation Team Review]
    Review --> Decision{Approved?}
    Decision -->|Yes| SetupStore[Set Up Storefront:<br/>Branding, Payout Details]
    Decision -->|No| Feedback[Send Feedback / Resubmission Guidance]
    Feedback --> Application
    SetupStore --> FirstListing[Create First Listing]
    FirstListing --> Publish[Publish -> Discoverable in<br/>Search & Style-Matched Feed]
    Publish --> End([Storefront Live])
```

---

## 9. Account Deletion Flow

```mermaid
flowchart TD
    Start([User requests Account Deletion<br/>in Settings]) --> ReAuth[Require Re-authentication]
    ReAuth --> Confirm[Show Consequence Summary<br/>+ Explicit Confirmation]
    Confirm --> Scheduled[Deletion Scheduled<br/>30-day Grace Window]
    Scheduled --> GraceLogin{User Logs In<br/>During Grace Window?}
    GraceLogin -->|Yes| Restore[Offer Restore Account]
    GraceLogin -->|No| Purge[Cascade Deletion Across<br/>All Services - Event Fan-out]
    Restore --> End1([Account Restored])
    Purge --> Anonymize[Anonymize/Erase PII,<br/>Retain Legally Required Records]
    Anonymize --> End2([Account Fully Deleted])
```

---

*Previous: [`10_Design_System.md`](10_Design_System.md) · Next: [`12_Security_Architecture.md`](12_Security_Architecture.md)*
