Telecom & E-Payment Services Admin Dashboard

A comprehensive, role-based enterprise admin dashboard designed to manage telecom operations, financial transactions, credit recharges, bill payments, and multi-tier user permissions.
🔒 Note: A live demo link is omitted to maintain system privacy, financial security, and data confidentiality.

🔐 Role-Based Access Control (RBAC)

The system enforces strict route and action permissions across four distinct user roles, managed via secure authentication (js-cookie & React Router v6):
• General Manager: Full access to all system modules, financial controls, and user management.
• Financial Manager: Access to dashboard analytics, credit recharges, financial statements, pricing lists, ISPs, apps, orders, inquiries, and customer account statements.
• Employee: Access to main overview, order processing, inquiry handling, and customer account statements.
• Point of Sale (POS): Restricted access to personal dashboard stats and order submission/tracking.

✨ Core Modules & Features

• Overview Dashboard: Real-time metrics displaying total POS terminals, staff count, available/credit balances, and daily transaction logs.
• Credit & Balance Management: Forms and approval workflows for standard balance recharges, credit limit top-ups, and direct balance additions.
• Financial Statements & Customer Ledgers: Detailed transaction history, individual operation breakdowns, and customer account statements with approve/reject processing.
• User & Account Administration: Full user lifecycle management (create, edit, ban/unban, assign agent status, adjust credit limits, manage roles, and set custom user pricing).
• Dynamic Pricing & Bulk File Operations: Manage unit and bill pricing tiers, transfer limits, and bulk import/export pricing sheets via file upload/download.
• Orders & Inquiries Processing: End-to-end handling of telecom balance requests, utility bills (water, electricity, landline, internet), app top-ups, fuel vouchers, and customer inquiries.
• Services & Providers Management: CRUD operations for supported applications, custom app pricing, and Internet Service Providers (ISPs).
• Resilient Data Tables & Error Handling: High-performance data grids (MUI X Data Grid), runtime error boundaries (React Error Boundary), and instant alerts (React Hot Toast).

🛠️ Tech Stack

• Framework: React 18 (Vite 5)
• UI & Styling: Material UI (MUI v5), MUI X Data Grid, Tailwind CSS, Styled Components
• Routing & Auth: React Router v6, js-cookie
• HTTP & Resilience: Axios, React Error Boundary, React Hot Toast

🚀 Getting Started

1. Clone the repository:bash
git clone https://github.com/your-username/telecom-dashboard.git
Use code with caution.
2. Install dependencies:bash
npm install
Use code with caution.
3. Set up environment variables:
Create a .env file in the root directory and add your API base URL:env
VITE_API_URL=your_backend_api_url_here
Use code with caution.
4. Run the development server:bash
npm run dev
Use code with caution.
Open http://localhost:5173 in your browser to view the dashboard.
