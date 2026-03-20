# Work-Shield
🛡️ WorkShield
AI-Powered Income Protection for Gig Workers
📌 Overview

WorkShield is an AI-enabled parametric insurance platform designed to protect delivery partners from income loss caused by external disruptions such as weather conditions, local restrictions, or platform-related issues.

Unlike traditional approaches that rely only on external APIs, WorkShield detects disruptions by analyzing real-time behavior patterns of nearby workers. This makes the system more adaptive, accurate, and difficult to manipulate.

The platform operates on a weekly pricing model and ensures a zero-claim experience, where payouts are triggered automatically when income loss is detected.

🚀 Problem Statement

Delivery partners in India often lose a significant portion of their income due to factors beyond their control:

Heavy rain or extreme weather

Pollution or environmental conditions

Sudden curfews or local restrictions

Platform outages or reduced order flow

Currently, there is no reliable system that compensates for these losses.

WorkShield addresses this by focusing only on income protection, not health, accidents, or vehicle damage.

💡 Our Approach

Instead of relying only on APIs, WorkShield treats workers themselves as a live signal network.

The system:

Monitors activity patterns (online status, movement, order acceptance)

Detects collective drops in activity within a local area

Identifies disruptions using behavior-based signals

Calculates estimated income loss

Automatically triggers payouts

This allows the platform to detect disruptions even when external data is unavailable or inaccurate.

⚙️ Key Features
🔹 Behavior-Based Disruption Detection

Identifies disruptions by observing sudden changes in worker activity rather than depending solely on external data sources.

🔹 Zero-Claim Insurance

Workers do not need to file claims. The system automatically detects income loss and processes payouts.

🔹 Weekly Subscription Model

Premiums are calculated on a weekly basis, aligned with the earning cycle of gig workers.

🔹 Dynamic Worker Clustering

Workers are grouped dynamically based on real-time location and activity instead of fixed zones.

🔹 Fraud Detection

Compares activity across nearby workers

Flags isolated or inconsistent behavior

Prevents false claims using pattern validation

🧠 How It Works

Workers register and subscribe to a weekly plan

Their activity data (mock/simulated) is continuously monitored

The system groups nearby workers dynamically

If a significant number of workers show reduced activity:

A disruption is detected

Expected earnings vs actual activity is compared

Income loss is calculated

Payout is triggered automatically

🏗️ Tech Stack

Java (Spring Boot), Python, React.js, MySQL, Apache Kafka, Redis, Google Maps API, Razorpay (Test Mode), Docker

🧪 Current Implementation

Simulated worker activity data

Basic disruption detection logic

Weekly policy management

Automated payout flow (mock integration)

Simple dashboard for visualization

⚠️ Challenges Faced

Defining disruption without hardcoded rules

Avoiding false positives during low-demand periods

Simulating realistic worker behavior data

Balancing accuracy with system simplicity

🎯 Future Scope

Integration with real delivery platform APIs

Improved ML models using real-world datasets

Advanced fraud detection using time-series analysis

More accurate pricing based on long-term behavior

Scalable real-time processing

🤝 Contribution

This project is part of an experimental approach to rethinking insurance for gig workers. Contributions, ideas, and improvements are welcome.

📄 License

This project is for academic and experimental purposes.
