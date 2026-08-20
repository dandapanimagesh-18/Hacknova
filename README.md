# AI Procurement ERP System

An enterprise-grade, full-stack **AI-Powered Procurement ERP System** built to enable near zero-touch execution across the complete procurement lifecycle:

$$\text{Suppliers} \rightarrow \text{Products} \rightarrow \text{Purchase Request} \rightarrow \text{RFQ} \rightarrow \text{Vendor Quotes} \rightarrow \text{AI Quote Analysis} \rightarrow \text{Vendor Comparison Matrix} \rightarrow \text{AI Recommendation} \rightarrow \text{Vendor Selection \& Override} \rightarrow \text{PO Generation} \rightarrow \text{Delivery Tracking} \rightarrow \text{Auto Inventory Update} \rightarrow \text{Invoice \& Payment} \rightarrow \text{Analytics \& AI Assistant}$$

---

## 🌟 Key Features

1. **Vendor Scorecards & Management**: Comprehensive supplier registry with live metrics for Ratings, Quality Score %, On-Time Delivery Rate %, total spend, and contact details.
2. **Purchase Requisition (PR)**: Departmental material requisitions, priority flags (`Urgent`, `High`, `Medium`, `Low`), approval workflows, and 1-click conversion to RFQs.
3. **RFQ Bidding & Vendor Invitations**: RFQ lifecycle management, submission deadlines, supplier invitation modals, and bid status tracking.
4. **Normalized Vendor Quotes**: Structured quotation responses capturing unit prices, GST, shipping, delivery days, payment terms (`Net 30/45/60`), and warranty terms.
5. **Side-by-Side Vendor Comparison Matrix**: Side-by-side comparison grid displaying all bid parameters with auto-highlighting for lowest price, fastest delivery, highest quality, and AI recommendation.
6. **AI Multi-Parameter Weighted Vendor Recommendation**:
   Formula: $\text{Weighted Score} = (\text{Price Cost} \times 0.30) + (\text{Quality} \times 0.25) + (\text{Delivery SLA} \times 0.20) + (\text{Rating} \times 0.10) + (\text{On-Time Rate} \times 0.10) + (\text{Terms} \times 0.05)$.
   Includes detailed trade-off analysis explaining why a vendor is selected over cheaper alternatives.
7. **Human-in-the-Loop Override**: Allows procurement managers to select an alternative vendor with a mandatory recorded justification reason for governance.
8. **Purchase Orders (PO)**: Automated PO creation from approved quotes with delivery tracking.
9. **Automatic Inventory Stock Update**: Goods receipt recording (`Delivered`) automatically increments product stock counts in the backend database.
10. **Finance, Invoices & Digital Payments**: PO matching, invoice due date tracking, and payment authorization (`NEFT/RTGS`, `UPI`, `Corporate Card`).
11. **Procurement Analytics & AI Anomaly Detection**: Category spend charts, monthly trends, price escalation alerts, and duplicate order checks.
12. **AI Smart Reorder Predictions**: Safety stock calculations and 1-click automated Purchase Request generation.
13. **Natural-Language AI Procurement Assistant**: Context-aware AI chatbot querying live ERP database state.
14. **Audit Trail**: Immutable governance log of approvals, overrides, and transactions.

---

## 🏗️ Technology Stack

- **Frontend**: React 19, Vite, Tailwind CSS, Lucide Icons, Recharts, Axios, React Router DOM
- **Backend**: Node.js, Express.js, Mongoose, JWT Authentication, bcryptjs, Express Validator
- **Database**: MongoDB with portable `MongoMemoryServer` (Zero manual database setup required)
- **AI Intelligence**: Google Gemini API (`@google/generative-ai`) with deterministic rule-engine fallback

---

## ⚡ Quick Start & Running Locally

### Prerequisites
- Node.js (v18+)
- npm (v9+)

### 1. Install & Start Backend Server
```bash
cd server
npm install
npm start
```
*The backend server will run on `http://localhost:5001`. It will automatically spin up an in-memory MongoDB server and pre-seed realistic enterprise data.*

### 2. Install & Start Frontend Client
```bash
cd client
npm install
npm run dev
```
*The React app will launch on `http://localhost:5173`.*

---

## 🔐 Demo Accounts & Roles

Use the 1-click **Demo Role Switcher** on the top header or sign in with:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@demo.com` | `admin123` |
| **Procurement Manager** | `procurement@demo.com` | `procurement123` |
| **Finance** | `finance@demo.com` | `finance123` |
| **Inventory Manager** | `inventory@demo.com` | `inventory123` |

---

## 📜 Complete End-to-End Demo Workflow

1. Open `http://localhost:5173` and click **Procurement Manager** demo login.
2. View executive KPIs, Spend Trends, and AI Intelligence highlights on the **Dashboard**.
3. Create a **Purchase Request** for laptops/monitors and click `Approve` $\rightarrow$ `Convert to RFQ`.
4. Open **RFQ Management**, invite suppliers, and navigate to **Vendor Comparison Matrix**.
5. Inspect the side-by-side quotation comparison table, AI Multi-Parameter Weighted Score, and Trade-Off Explanation.
6. Click `Select & Issue Purchase Order` (or exercise a human override with recorded reason).
7. In **Purchase Orders**, click `Receive Delivery & Update Stock` to trigger the **automatic inventory stock count increment**.
8. Ask the **AI ERP Assistant** plain-English questions regarding live spend or stock.
9. Review the **Audit Trail** for full decision history.
