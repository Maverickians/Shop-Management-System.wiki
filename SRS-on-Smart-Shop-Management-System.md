# Introduction
## Purpose
The purpose of this SRS document is to provide a detailed description of the software system designed for a super shop. The system aims to manage various aspects of supermarket operations, including purchasing, stock management, payment processing, customer tier management, return and reimbursement processes, and loyalty points. This document will guide the development and ensure all stakeholder requirements are met effectively.

## Intended Audience
The intended audience for this SRS includes:

### Project Managers
- **Role**: They are responsible for overseeing the entire project lifecycle.
- **Responsibilities**:
  - Understanding and defining the project scope and requirements by engaging with stakeholders.
  - Creating detailed project plans, timelines, and budgets.
  - Coordinating with different teams to ensure the project stays on track.
  - Managing risks and resolving any issues that arise during the project.
  - Ensuring that the project meets its goals and delivers value to the stakeholders.

### Developers
- **Role**: They are tasked with designing and implementing the system according to the specifications.
- **Responsibilities**:
  - Writing clean, efficient, and maintainable code.
  - Developing the system architecture and integrating various components.
  - Collaborating with project managers to understand requirements and with testers to ensure quality.
  - Conducting unit tests and debugging to ensure the system functions correctly.
  - Continuously improving the system based on feedback and new requirements.

### Testers
- **Role**: They ensure that the system meets the specified requirements and is free of defects.
- **Responsibilities**:
  - Creating comprehensive test plans and test cases.
  - Executing various types of testing, including functional, performance, and security testing.
  - Identifying, documenting, and tracking bugs and issues.
  - Working closely with developers to resolve any defects.
  - Verifying that the system meets quality standards and user expectations.

### End Users
- **Role**: These are the individuals who will use the system in their daily operations.
- **Responsibilities**:
  - **Super Shop Employees**: Using the system for tasks such as inventory management, sales processing, and customer service.
  - **Branch Managers**: Overseeing branch operations, generating reports, and making strategic decisions based on system data.

## Product Scope

### Inventory Management
1. Track and manage stock levels in real-time, ensuring that inventory data is always up-to-date.
2. Facilitate the addition of new supplies and removal of outdated or sold items.
3. Generate alerts for low stock levels to prevent stockouts and ensure timely replenishment.
4. Provide detailed reports on inventory turnover, helping to identify fast-moving and slow-moving items.
5. Support barcode scanning for efficient inventory tracking and management.

### Customer Management
1. Tier customers into categories such as Platinum and Diamond based on their purchase history and loyalty points.
2. Manage customer profiles, including contact information, purchase history, and preferences.
3. Track and update loyalty points based on customer purchases and interactions.
4. Provide personalized offers and discounts to loyal customers based on their tier.
5. Generate reports on customer behavior and trends to help tailor marketing strategies.

### Returns and Reimbursements
1. Process product returns efficiently, ensuring that returned items are logged and tracked.
2. Manage reimbursement policies based on customer tier and product condition, offering partial or full refunds as appropriate.
3. Generate return authorization numbers (RAN) to streamline the return process.
4. Track the status of returns and reimbursements, providing updates to customers.
5. Analyze return data to identify common issues and improve product quality and customer satisfaction.

### Daily Deals and Discounts
1. Offer special deals and discounts that can be configured by branch managers to attract more customers.
2. Schedule deals and discounts in advance, allowing for automated activation and deactivation.
3. Customize deals based on customer segments, product categories, or specific items.
4. Track the performance of deals and discounts, analyzing their impact on sales and customer engagement.
5. Provide customers with notifications about ongoing and upcoming deals through various channels such as email, SMS, and in-app notifications.

## Risk Definition

The development and implementation of the Smart Shop Management System involve several risks that need to be identified and managed to ensure the project's success. The following are the key risks associated with this project:

### Technical Risks
1. **System Integration**: Challenges in integrating various components and technologies could lead to delays and increased costs.
2. **Data Security**: Ensuring the security of sensitive customer and inventory data is critical. Any breach could result in significant financial and reputational damage.
3. **Scalability**: The system must be able to handle increasing amounts of data and users as the business grows. Failure to scale effectively could impact performance and user satisfaction.
4. **Technology Obsolescence**: Rapid changes in technology could render parts of the system obsolete, requiring additional time and resources for updates.

### Operational Risks
1. **User Adoption**: Ensuring that all users, including managers, employees, and customers, are adequately trained and comfortable using the system is essential. Resistance to change could hinder the system's effectiveness.
2. **Maintenance and Support**: Ongoing maintenance and support are necessary to address any issues that arise post-deployment. Inadequate support could lead to prolonged downtimes and user dissatisfaction.
3. **Vendor Dependence**: Relying on third-party vendors for certain components or services could pose risks if the vendor fails to deliver as expected or goes out of business.

### Project Management Risks
1. **Scope Creep**: Uncontrolled changes or additions to the project scope can lead to delays, increased costs, and resource strain.
2. **Resource Allocation**: Ensuring that the project has sufficient resources, including skilled personnel and budget, is crucial. Misallocation or shortages could impact project timelines and quality.
3. **Timeline Adherence**: Meeting project deadlines is essential for timely delivery. Any delays in the project schedule could affect the overall success of the system.

### External Risks
1. **Regulatory Compliance**: The system must comply with relevant laws and regulations. Non-compliance could result in legal penalties and operational disruptions.
2. **Market Changes**: Changes in the market environment, such as new competitors or shifts in customer preferences, could impact the system's relevance and effectiveness.
3. **Economic Factors**: Economic downturns or fluctuations could affect the project's budget and the overall business environment.


# Overall Description
\label{Overall Description}

## User Classes and Characteristics
- **Branch Managers**: Responsible for configuring deals and discounts, overseeing store operations, and ensuring smooth functioning of the store. They also monitor sales performance and manage staff schedules.
- **Sales Staff**: Handle customer transactions, manage returns, and provide customer service. They assist customers with their purchases, answer queries, and ensure a pleasant shopping experience.
- **Warehouse Staff**: Manage inventory and stock levels, including adding new supplies and removing outdated or damaged items. They ensure that the inventory is well-organized and up-to-date.
- **Customers**: Purchase goods from the store, accumulate loyalty points, and request returns or deliveries. They interact with the system to browse products, place orders, and track their purchases.
- **System Administrators**: Maintain the system, manage user permissions, and handle technical issues. They ensure that the system is secure, up-to-date, and running smoothly.
- **Data Entry Operators**: Add products to the inventory, update product information, and ensure that the inventory data is accurate and current. They play a crucial role in maintaining the integrity of the inventory database.

## User Needs

The Smart Shop Management System is designed to meet the needs of various users, including managers, employees, and customers. The following are the key user needs identified for this system:

### Managers
1. **Inventory Control**: Managers need the ability to track and manage inventory levels in real-time, ensuring that stock is always up-to-date and preventing stockouts.
2. **Sales Monitoring**: Managers require tools to monitor sales performance, generate sales reports, and analyze sales data to make informed business decisions.
3. **Customer Insights**: Access to detailed customer profiles and purchase histories to tailor marketing strategies and improve customer satisfaction.
4. **Operational Efficiency**: Tools to streamline daily operations, including managing employee schedules, processing returns, and handling vendor relationships.
5. **Security and Compliance**: Ensuring that the system complies with relevant regulations and that sensitive data is protected.

### Employees
1. **Ease of Use**: A user-friendly interface that allows employees to quickly learn and efficiently use the system for tasks such as sales processing and inventory management.
2. **Task Management**: Tools to manage daily tasks, including restocking shelves, processing transactions, and handling customer inquiries.
3. **Support and Training**: Access to training materials and support resources to help employees effectively use the system and resolve any issues that arise.

### Customers
1. **Seamless Shopping Experience**: A smooth and efficient shopping experience, both in-store and online, with easy access to product information and availability.
2. **Personalized Offers**: Receiving personalized offers and discounts based on their purchase history and loyalty tier.
3. **Loyalty Program**: A robust loyalty program that rewards customers for their purchases and encourages repeat business.
4. **Customer Support**: Access to responsive customer support for any issues or inquiries related to their shopping experience.
5. **Notifications and Alerts**: Receiving timely notifications about new products, special deals, and important updates.

## Operating Environment
### Hardware Requirements
- **Android Devices:** The system should be compatible with a range of Android devices, including smartphones and tablets.
- **Peripheral Devices:** The system should support integration with peripheral devices such as:
  - Barcode scanners (via Bluetooth or USB)
  - Receipt printers (via Bluetooth or USB)

### Software Requirements
- **Android Version:** The app should be compatible with Android version 8.0 (Oreo) and above.
- **Web-Based Access:** If applicable, the system should provide web-based access for branch managers and administrators to manage operations remotely.

### Network Requirements
- **Internet Connectivity:** The system should operate over a secure and reliable internet connection to ensure data integrity and availability.

## Constraints
### Security Constraints
- The system must ensure that all sensitive data, including customer information and payment details, are encrypted during transmission and storage using industry-standard encryption protocols.
- Authentication processes must support multi-factor authentication (MFA) for administrators and managers to enhance security.
- All user sessions must automatically expire after a period of inactivity to prevent unauthorized access.
- Access to customer data and financial information is restricted based on user roles (e.g., managers can view revenue, but employees cannot).

### Performance Constraints
- The system must be able to handle at least 1,000 concurrent users without significant degradation in performance.
- Response times for key user actions (e.g., adding items to the cart, checking out, and viewing product details) should not exceed 3 seconds under normal operating conditions.
- Inventory updates must be processed in real time to prevent discrepancies between available stock and customer purchases.

### Usability Constraints
- The system must be accessible via desktop, tablet, and mobile devices, ensuring responsive design for various screen sizes.
- User interface elements must comply with accessibility standards (e.g., WCAG 2.1) to ensure that customers with disabilities can use the platform without barriers.
- The system must offer a multilingual interface to cater to a diverse user base.

### Data Storage and Integrity Constraints
- All customer transaction data, including order history, must be stored for at least five years for auditing and legal compliance.
- Inventory data must be stored with high accuracy, and any system failure must not result in data loss. Regular backups must be maintained to recover from potential data corruption or loss.
- The system should prevent the duplication of records for customer accounts, orders, or product inventory.

### Legal and Compliance Constraints
- All financial transactions must follow relevant tax laws and generate appropriate reports for taxation and auditing purposes.
- Return and refund policies implemented in the system must adhere to the store's legal obligations and local consumer protection laws.

### Operational Constraints
- The system must be available 24/7, with planned maintenance occurring during non-peak hours and users being notified in advance of any downtime.
- The system must integrate with existing payment gateways, ensuring compatibility with major credit cards, digital wallets, and other payment options.

### Third-Party Integration Constraints
- The system must be able to integrate seamlessly with third-party vendor systems to manage product returns and inventory replenishment.
- Integration with loyalty program services and gift card providers must follow external system specifications and ensure compatibility.

### Scalability Constraints
- The system must be scalable to accommodate an expanding customer base and increasing sales volume without requiring significant modifications.
- The architecture must support the addition of new features (e.g., new loyalty programs, discounts) without major rework.

### Time Constraints
- The system must process returns and refund requests within 24 hours of customer submission.
- Any offers, promotions, or loyalty points must be updated in real time across the platform.

## Assumptions

The Software Requirement Specification (SRS) is based on the following assumptions:

### User Participation
Assumes that users, including managers and customers, will actively participate in platform activities, such as managing accounts and performing transactions. This assumption forms the basis for the seamless borrowing and lending processes envisioned for the smart shop management system. Managers will handle regular stocking of inventory, allow transactions to happen, offer daily deals, and return damaged/expired goods to vendors. Customers will buy products, receive notifications, and enjoy other privileges.

### User Proficiency
Assumes that managers, employees, and customers have a basic understanding of the system developed for them, allowing them to navigate and utilize the system effectively.

### Administrator Authority
Assumes that administrators have the necessary skills and authority to manage and monitor all aspects of the shop management system, ensuring a compliant user base.

### Document Accessibility
Assumes that all intended users have access to the SRS and can comprehend its content effectively, fostering a unified understanding of the project.

### Document Relevance
Assumes that the tailored information in the SRS accurately addresses the specific needs and concerns of each stakeholder group.

### Aligned Objectives
Assumes that the information provided in the SRS accurately aligns with the objectives and expectations of developers, testers, and project managers.

# Requirements

## Functional Requirements

### Providing Customer Notifications
As a **Customer**, I want to get notified if the products that I bought earlier have a discount on them on a particular day so that I can decide if I want to purchase them again.

**Success:**
1. Notifications are sent to customers when products they previously bought go on discount.
2. Customers can decide to repurchase discounted products based on the notifications.
3. After a purchase, if the customer’s tier changes, they will be notified and receive discounts accordingly.

**Failure:**
1. If the notification system fails, customers do not receive alerts about discounts on previously purchased products.
2. Customers miss out on potential savings due to lack of timely notifications.
3. If the system fails to notify customers about tier changes, they may not receive the appropriate discounts.

### Transaction Notifications and Text Receipts
As a **Customer**, I want to receive a text receipt on my phone every time I complete a transaction with the shop, so that I can have a complete and accessible record of my transaction for my records.

**Success:**
1. Both the customer and the store manager receive accurate and timely notifications for each completed transaction. Notifications contain all relevant transaction details, including item descriptions, amounts, and transaction times.
2. Customers receive text receipts promptly after the transaction is completed. Text receipts include comprehensive information, such as the transaction date, itemized list of purchases, total amount spent, and any applicable taxes or discounts.
3. Notifications and text receipts are sent reliably and without significant delays, ensuring customers and managers have immediate access to transaction details.

**Failure:**
1. Notifications are not sent to either the customer or the store manager, or the notifications contain incomplete or incorrect information. Notifications are delayed or fail to reach the intended recipients.
2. Customers do not receive text receipts after transactions, or the text receipts contain incorrect or incomplete information. Text receipts are delayed or not delivered to the customer’s phone.
3. The information in the notifications or text receipts does not match the actual transaction details, leading to discrepancies and confusion.
4. There are frequent issues with the delivery of notifications or text receipts due to technical failures, network issues, or incorrect contact details.

### Customer Profile Access and Information Management
As a **Customer**, I want to view my profile so that I have access to my basic information related to the shop.

**Success:**
1. Customers can view their profile and access their basic information related to the shop.
2. Customers can see all their purchase history, total purchases, and tier level.
3. Customers can update their personal information such as name, email, and contact number.
4. Customers can view their loyalty points and rewards.
5. Customers can see their saved payment methods for quicker checkouts.
6. Customers can access their order tracking information for recent purchases.

**Failure:**
1. If the profile view fails to load, customers are unable to access their basic information, purchase history, total purchases, and tier level.
2. If the system fails to update personal information, customers may not have the latest details reflected in their profile.
3. If loyalty points and rewards are not displayed correctly, customers may not be aware of their benefits.
4. If saved payment methods are not accessible, customers may face delays during checkout.
5. If order tracking information is not available, customers may not be able to track their recent purchases.
6. If the wishlist management fails, customers may not be able to view or update their wishlist items.

### Payment Processing
As a **Customer**, I want to make payments using various methods so that I can complete my purchase conveniently.

**Success:**
1. Payments are successfully processed, and receipts are issued.
2. Users can view and manage their payment history accurately.
3. After a successful payment, a loyalty point will be added to the customer’s profile.
4. An SMS notification will be sent to the customer confirming the payment.
5. A summary of the transaction will be sent to the manager.
6. The stock of each product will be updated on the system.

**Failure:**
1. Payment failures (e.g., declined card) prompt error messages and offer alternative payment options.
2. If the total payable amount is not paid, the decision will be based on the customer’s tier.
3. Refunds and adjustments are handled according to store policies.

### Receiving Return/Refund Request from Customer for Damaged Items
As a **Customer**, I want to return products and receive refunds or exchanges according to store policies so that I can resolve issues with my purchases.

**Success:**
1. Returns are accepted and processed within the allowed timeframes, with appropriate refunds or exchanges issued.
2. Communication regarding the status of returns is clear and timely.
3. If the customer is a diamond tier member, they are entitled to receive a refund instead of an exchange if they wish so.
4. The refund amount will be variable according to the product type and customer tier and how long the refund request is imposed after the purchase. (These terms will be set and may be subject to change as the manager sees fit).

**Failure:**
1. Returns outside the allowed timeframes or for items not meeting the return criteria are rejected with explanations.
2. Return requests are handled based on the condition of the product and customer tier.
3. Low tier customers do not receive a refund but need to buy alternative products.

### Provisioning the Store with Supplies
As a **Data Entry Operator**, I want to assign an ID number to each new supply when restocking so that the product details can be easily tracked and managed in the store's inventory system.

**Success:**
1. The system allows the sales representative to input a unique ID number for each new supply.
2. The ID number is associated with the product details in the inventory system.
3. The product details are accurately updated in the system with the new ID.

**Failure:**
1. If the system fails to accept or properly store the unique ID number, the supply details are not recorded correctly.
2. If the product details are not updated or associated with the ID number, it leads to inaccuracies in inventory tracking.
3. In case of duplicate ID numbers or system errors, the sales representative receives an appropriate error message to address the issue.

### Returning Defective Products to the Vendor
As a **Store Manager**, I want to return damaged goods to the vendor before they are shelved, so that the store is not burdened with unsellable items.

**Success:**
1. The system allows managers to successfully initiate returns and specify reasons for the return.
2. Inventory is updated in real-time when the return is processed.
3. Notifications are sent to both the vendor and the store manager once the return is initiated and completed.
4. The system provides clear tracking of return status (e.g., initiated, shipped, completed) at each stage.
5. The system correctly processes compliant return requests based on store policies.
6. Accurate records of the returns are generated for future audits.

**Failure:**
1. The system fails to initiate a return request, preventing the return of damaged goods.
2. Inventory is not updated correctly, resulting in inaccurate stock levels.
3. Notifications to the vendor or manager fail, causing a lack of communication and delays in the return process.
4. The system approves returns that do not comply with store policies, leading to unnecessary or invalid returns.
5. Incorrect or partial returns are not flagged or addressed, leading to discrepancies in the return process.
6. The system does not provide return status tracking, leaving the return's progress unknown to both the vendor and manager.

### Administration of Loyalty Points and Discount Programs
As a **Customer**, I want to earn loyalty points for every dollar spent and use them for discounts on future purchases so that I can benefit from discounts based on my accumulated points and membership level.

**Success:**
1. The system automatically adds 1 loyalty point for every taka spent during a purchase.
2. The total loyalty points are updated in the customer’s profile immediately after the purchase.
3. Customers can use loyalty points when their balance is 100 or more.
4. For 100 loyalty points, a \$100 discount is applied to the purchase.
5. For platinum members, 105 loyalty points earn a \$105 discount.
6. For crown members, 110 loyalty points earn a \$110 discount.
7. The discount is applied based on the customer’s membership level (standard, platinum, or crown) and the points they have available.
8. The system correctly identifies the membership level and applies the appropriate discount amount.

**Failure:**
1. If the system fails to add loyalty points accurately for each dollar spent, the customer’s profile does not reflect the correct points balance.
2. If the system does not allow redemption of points below the 100-point threshold or fails to apply the discount correctly based on membership level, customers will not receive the intended benefits.
3. Errors occur if the discount amounts for platinum or crown members are not applied correctly, leading to incorrect discount application.
4. In case of a system malfunction or miscalculation, the discount applied might not match the customer’s available points or membership benefits, leading to dissatisfaction and potential disputes.

### Purchasing and Redeeming Gift Cards
As a **Customer**, I want to buy a gift card for someone and provide their contact number so that the gift card value is added to their profile, and both the giver and receiver earn loyalty points, so that both I and the recipient benefit from additional loyalty points, and the recipient can use the gift card value for discounts on their purchases.

**Success:**
1. The system allows the customer to purchase a gift card and enter the recipient’s contact number.
2. The gift card value is added to the recipient’s profile upon purchase.
3. Both the buyer and the recipient receive 20 loyalty points each as a reward for the gift card transaction.
4. The recipient’s profile is updated with the gift card value, which can be used for discounts on future purchases.
5. The recipient can redeem the gift card for discounts according to its value, as with any other store credit.
6. The system correctly awards 20 loyalty points to both the customer who purchases the gift card and the recipient.
7. The points are added to their respective profiles immediately upon the completion of the gift card purchase.

**Failure:**
1. If the system fails to record the recipient’s contact number or add the gift card value to their profile, the recipient will not receive the intended benefits.
2. If the loyalty points are not correctly awarded to both the buyer and recipient, the intended reward for the transaction is lost.
3. If the gift card value is not properly applied to the recipient’s profile or is not redeemable, the recipient cannot use it for discounts.
4. Errors in applying the gift card value can result in incorrect discount amounts or failed transactions.
5. If the system does not credit the 20 loyalty points to both the giver and the receiver, the loyalty reward for purchasing and receiving the gift card will not be realized, leading to dissatisfaction.

### Tier-Based Customer Privileges
As a **Customer**, I want to receive special deals and privileges based on my customer tier, so that I can benefit from tailored offers and discounts.

**Success:**
1. Accurate Tier Benefits: Customers are correctly assigned to their respective tiers, and discounts and privileges are applied accurately.
2. Immediate Updates: Changes in a customer’s tier status are immediately reflected in the system, ensuring they receive appropriate benefits without delay.
3. Customer Awareness: Notifications about tier changes, upcoming deals, and exclusive privileges are effectively communicated to customers.
4. Visible and Accessible Deals: All tier-based deals and benefits are visible during the shopping and checkout process, enhancing customer satisfaction.

**Failure:**
1. Incorrect Tier Assignment: Customers are incorrectly placed in the wrong tier, leading to misapplied discounts or missed benefits.
2. Delayed Tier Updates: Changes in tier status are not reflected immediately, causing delays in providing benefits to eligible customers.
3. Lack of Communication: Customers do not receive notifications about their tier status or upcoming tier-based promotions, causing confusion or dissatisfaction.
4. Inaccessible Tier-Based Deals: Tier-based discounts or offers are not visible or applied during checkout, leading to customer frustration.


