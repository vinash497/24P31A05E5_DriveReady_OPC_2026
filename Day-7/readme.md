
# AI-Powered Bakery Order Management System

An AI-assisted bakery ordering application that extracts cake-order details from natural-language customer messages, calculates the order total, and asks the bakery owner to approve the order before saving it.

The application uses **Groq, LangChain, and LangGraph** to process orders through a structured workflow. Approved orders are stored in a CSV file.

## Features

- **Natural-Language Order Extraction:** Customers can describe their cake orders in normal messages.
- **Structured Order Details:** Extracts customer name, cake item, quantity, pickup date, and eggless preference.
- **Automatic Price Calculation:** Calculates the total based on configured menu prices.
- **Owner Approval:** Requests owner approval before confirming an order.
- **Approval-Based Storage:** Saves orders only after owner approval.
- **CSV Order Management:** Stores approved orders in `data/orders.csv`.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Groq | Language model provider |
| LangChain | LLM integration and structured output |
| LangGraph | Workflow orchestration |
| Pydantic | Data validation |
| python-dotenv | Environment variable management |
| CSV | Order data storage |

## Project Structure

```text
code/
│
├── app.py
├── graph.py
├── tools.py
├── requirements.txt
│
├── data/
│   └── orders.csv
│
├── tests/
│   └── test.csv
│
└── README.md
```

## Prerequisites

Before running the application, make sure you have:

- Python 3.10 or later
- Groq API key
- Internet connection
- VS Code or any Python-supported editor

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd code
```

### 2. Create a Virtual Environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder with your actual API key.

**Important:** Never upload your `.env` file or API key to GitHub.

## Running the Application

Run the following command from the project root:

```bash
python app.py
```

The application starts an interactive command-line session.

### Example Customer Interaction

**Customer Input:**

```text
Hi, I'm Rajesh. I need 2 chocolate cakes
for December 5. Make them eggless.
```

The AI extracts the order details and calculates the total price.

The bakery owner is then asked to approve or decline the order.

**To approve:**

```text
yes
```

**To decline:**

```text
no
```

**To exit:**

```text
quit
```

## Menu and Pricing

The current menu and prices are defined in `tools.py`.

| Cake Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Price Calculation

```text
Total Price = Item Price × Quantity
```

## Order Processing Workflow

The application follows a structured AI-powered workflow:

1. **Customer Input:** Customer enters the cake-order requirements.
2. **Sales Node:** Groq LLM extracts order details using the Pydantic Order schema.
3. **Price Calculation:** The application calculates the total order amount.
4. **Owner Approval:** The workflow pauses and requests owner approval.
5. **Decision:**
   - If approved, the order is saved.
   - If declined, the order is rejected without being saved.
6. **Customer Response:** The application displays the corresponding response.

### Workflow Architecture

```text
Customer Message
       |
       v
Sales Node
(Extract Order Details)
       |
       v
Calculate Total Price
       |
       v
Owner Approval
       |
       +-------------------+
       |                   |
    Approved             Declined
       |                   |
       v                   v
Save Order to CSV     Decline Order
       |
       v
Confirmation Message
```

## Data Storage

Approved orders are stored in:

```text
data/orders.csv
```

The CSV file contains the following fields:

| Field | Description |
|---|---|
| name | Customer name |
| item | Cake item |
| qty | Order quantity |
| date | Pickup date |
| eggless | Eggless preference |
| total | Total order amount |

Only approved orders are stored in the CSV file.

## Testing

The project includes a sample test file:

```text
tests/test.csv
```

It contains example questions and expected keywords related to:

- Cake prices
- Eggless cake availability
- Same-day orders
- Delivery-related questions
- Multiple cupcake orders

This file provides example test cases and is not an automatically executed test suite in the current application.

## Implementation Notes

- The current application is a command-line prototype.
- Owner approval is handled interactively through the terminal.
- LangGraph uses `InMemorySaver` for workflow checkpointing.
- Checkpoint data is not persistent across application restarts.
- Each customer order receives a new thread ID.
- Pickup dates are stored as extracted text.
- The application currently supports three menu items.
- ChromaDB is listed in the dependencies but is not currently used by the submitted application code.

## Future Enhancements

- Web-based customer ordering interface.
- Database integration for persistent storage.
- Automated order tracking.
- Date validation and standardization.
- Delivery availability checking.
- Bakery owner dashboard.
- Order history and management.
- Persistent workflow checkpoint storage.

