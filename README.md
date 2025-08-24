# ShopTheArea Cypress Tests

This repository contains automated end-to-end tests for the [ShopTheArea](https://shopthearea.netlify.app/) application using Cypress.

## 🚀 Project Overview
The purpose of this project is to showcase Cypress automation skills by writing clean, maintainable test cases for a real-world e-commerce demo application.  
This project is created as part of my **portfolio work** to demonstrate automation skills to recruiters and hiring managers.

## 🛠 Tech Stack
- [Cypress](https://www.cypress.io/) – JavaScript end-to-end testing framework
- Mocha + Chai (comes built-in with Cypress)
- Node.js

## 📂 Project Structure
shopthearea-cypress-tests/
cypress/
 ├── e2e/         # Test cases
 ├── fixtures/    # Test data
 ├── support/     # Commands & config
 └── reports/     # Test reports (future enhancement)

 ## ⚙️ Installation & Setup  

```bash
# Clone the repository
git clone https://github.com/Meenashi710/shopthearea-cypress-tests.git

# Navigate to project
cd shopthearea-cypress-tests

# Install dependencies
npm install


## 🧪 Test Scenarios (Planned)
- User Registration  
- User Login  
- Product Browsing  
- Adding items to Cart  
- Checkout flow  


🎯 Test Strategy

Covers smoke & regression flows for the application.

Validates login, navigation, and form submissions.

Uses fixtures for test data where needed.