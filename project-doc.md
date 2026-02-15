ML Anomaly Detection vs. Static Thresholds
🎯 Comparing the Two Approaches
Now that you've experienced ML-based anomaly detection, let's compare it to the traditional static threshold approach you might be familiar with.
📊 Side-by-Side Comparison
Aspect	Static Thresholds	ML Anomaly Detection
Configuration	Manual threshold setting
(e.g., "CPU > 80%")	Automatic learning from data
(trains on historical patterns)
Adaptation	Static - requires manual updates	Dynamic - adapts to changes
Context Awareness	No time/pattern awareness	Understands daily/weekly cycles
False Positives	High (expected spikes trigger alerts)	Low (80-95% reduction)
Missed Issues	Problems below threshold go undetected	Catches unusual patterns even below threshold
Best Use Cases	Hard limits (disk 95% full, memory exhaustion)	Dynamic metrics (CPU, network, request rates)
✅ When ML Wins
Scenario 1: Business Hours Pattern
Static: CPU hits 75% every day at 2 PM (business hours) → Alerts daily (false positive)ML: Learns "75% at 2 PM is normal" → No alert
Scenario 2: Subtle Degradation
Static: CPU slowly climbs from 30% to 65% over a week (below 80% threshold) → No alertML: Detects "65% is unusual compared to historical 30%" → Alert (caught early!)
Scenario 3: Unusual Overnight Activity
Static: CPU at 60% at 3 AM (below 80% threshold) → No alertML: Knows "3 AM CPU is normally 10-15%" → Alert (potential security issue!)
⚠️ When Static Thresholds Win
Hard Resource Limits
Disk at 95% full is always a problem, regardless of patterns. No need for ML here—a simple threshold works perfectly.
Compliance Requirements
Some regulations require fixed thresholds for auditing. "Memory must never exceed X" is a compliance rule, not a pattern-learning problem.
Simplicity & Explainability
Static thresholds are easier to explain to non-technical stakeholders: "We alert when CPU > 80%" is simpler than "We alert on statistical deviations from learned patterns."
🎯 Best Practice: Hybrid Approach
In production, the best strategy combines both:
* ML for dynamic metrics: CPU, memory, network traffic, request rates, latency
* Static for hard limits: Disk space, file descriptors, connection limits
* Layered alerts: Alert if (ML anomaly detected) OR (critical threshold breached)
This gives you intelligent, context-aware monitoring with a safety net for critical resource limits!



Congratulations!
You've Successfully Deployed AI-Powered Monitoring!
🚀 What You've Accomplished
* ✅ Accessed and explored a pre-built monitoring dashboard with key system metrics
* ✅ Trained an IsolationForest ML model on real CPU metrics from Prometheus
* ✅ Applied feature engineering to capture patterns (rolling stats, rate of change, seasonality)
* ✅ Ran real-time anomaly detection on live data using your trained model
* ✅ Interpreted anomaly scores and understood why certain patterns were flagged
* ✅ Compared ML vs. static threshold approaches and learned when to use each
* ✅ Understood proactive observability—how AI catches issues before they cause outages
🧠 Skills You've Gained
Technical Skills:
* Training ML models (IsolationForest) on time-series metrics
* Feature engineering for anomaly detection
* Real-time model inference and anomaly scoring
* Prometheus API integration for data fetching
* Python scripting for ML workflows
Conceptual Understanding:
* How IsolationForest isolates anomalies using random partitioning
* The importance of feature engineering for pattern recognition
* Statistical anomaly detection vs. threshold-based alerting
* Proactive vs. reactive monitoring approaches
* Trade-offs between ML and traditional monitoring methods
🎯 Real-World Impact
The skills you've developed in this lab are used by industry leaders:
* Netflix uses ML anomaly detection to monitor streaming service health across millions of devices
* Uber applies time-series ML to detect issues in their ride-sharing platform before customers are affected
* AWS CloudWatch offers anomaly detection for resource monitoring across the entire AWS fleet
* Companies report 70-90% reduction in MTTD (Mean Time To Detect) and 80-95% fewer false alerts with ML-powered monitoring
📈 The AIOps Journey Continues
You've now completed Module 4 of the AIOps Foundations course:
✅ Module 1: AI in AIOps - Data to Decisions
✅ Module 2: Collecting the Data Fuel  
✅ Module 3: Basic Analysis with PromQL
✅ Module 4: AI-Powered Anomaly Detection ← YOU JUST COMPLETED! 🎉
🔜 Module 5: AI-Driven Forecasting for Proactive Operations
You've built the complete foundation: high-quality data, powerful analysis, and now intelligent AI-driven insights!
🔮 What's Next: AI-Driven Forecasting
In Module 5, you'll learn to predict the future:
* 📊 Forecast resource needs before you run out
* 🔮 Predict capacity requirements for upcoming traffic
* ⏰ Proactive scaling based on ML predictions
* 💰 Cost optimization by anticipating demand
* 🎯 SLA protection through predictive alerting
Move from reactive (alerting on issues) to proactive (preventing issues before they happen)!
🌟 You're Now an AI-Powered Monitoring Practitioner! 🌟
You've trained and deployed your first production-ready ML model for anomaly detection. You've experienced how machine learning transforms monitoring from reactive to intelligent. This is the future of observability!
🚀 Keep building, keep learning, and keep making your infrastructure smarter! 🚀




AI-Driven Forecasting for Proactive Operations
🎯 Overview
Welcome to Module 5 of the AIOps Foundations course! This is where you transition from reactive and detective operations to predictive operations—you'll deploy your first AI-powered forecasting workflow using machine learning to predict future resource usage. You'll move beyond responding to incidents or detecting anomalies to preventing problems before they occur by forecasting capacity needs days or weeks in advance.
In Module 4, you learned to detect anomalies using machine learning to identify unusual behavior. Now, you'll see how time-series forecasting transforms operations by predicting when resources will be exhausted, enabling proactive capacity planning and preventing incidents before users are impacted.
What Makes This Lab Unique: Instead of using expensive commercial forecasting tools, you'll build a production-ready forecasting system using Facebook's open-source Prophet library. This approach gives you complete control, transparency, and zero licensing costs—perfect for understanding how AI-driven forecasting actually works in the real world.

💎 Why This Lab Matters: From Reactive to Predictive Operations
Remember the AIOps Pyramid from Module 1? 🏗️
⚡
3. Intelligent Actions
← (Future: Auto-remediation)
🧠
2. AI-Driven Insights
(Anomaly Detection, Forecasting)
← 🎯 YOU ARE HERE! (Module 4 and 5)
📊
1. High-Quality Data
← ✅ (Modules 1, 2, and 3)
You've built the foundation—now complete the AI insights layer. You have:
* ✅ Module 2: Collected high-quality metrics from Prometheus
* ✅ Module 3: Analyzed data with PromQL and created alerts
* ✅ Module 4: Detected anomalies with machine learning
Module 5 adds the forecasting layer that makes your operations truly proactive.
🚨 The Problem with Reactive Operations
How Operations Work Today (Even with Anomaly Detection):
Most organizations operate in one of these modes:
Mode 1: Static Threshold Alerts (Traditional)
* "Alert when disk > 90%"
* "Alert when memory < 1 GB free"
* Problem: By the time the alert fires, you're already in trouble
Mode 2: Anomaly Detection (Module 4)
* "Alert when behavior is statistically unusual"
* Catches issues earlier than thresholds
* Problem: Still reactive—you're alerted when the problem is happening, not before
Both approaches are reactive because they respond to current or recent data, not future predictions.
The Critical Problems This Creates:
1. Emergency Response Mode 🚨
    * Real scenario: Friday afternoon, disk usage hits 95%. Emergency procurement needed. Hardware takes 3-5 business days. Service degraded all weekend while waiting for delivery.
    * Impact: Emergency purchases cost 2-3x normal prices, rushed decisions, weekend outages
2. Insufficient Lead Time ⏰
    * Real scenario: Monday morning, memory usage alert fires at 92%. By the time you provision new capacity (approval → procurement → deployment = 1-2 weeks), the application has already crashed twice.
    * Impact: Incidents occur during the procurement lag time
3. No Budget Planning 💰
    * Real scenario: Finance asks in Q3: "How much infrastructure budget do we need for Q4?" Without forecasting, you guess based on current usage. You're 40% under-budgeted, leading to emergency purchases.
    * Impact: Budget overruns, missed planning cycles, denied capacity requests
4. Unpredictable Scaling 📈
    * Real scenario: Your SaaS product grows from 1,000 to 10,000 users over 6 months. Without forecasting, you scale reactively—adding capacity only when alerts fire. Result: 5 performance incidents during growth.
    * Impact: Poor user experience, churn, reputation damage
5. Wasted Resources 💸
    * Real scenario: You over-provision "just in case" because you don't know future needs. Your infrastructure runs at 30% utilization. Finance sees waste and cuts your budget.
    * Impact: Either waste money on unused capacity OR risk under-provisioning
6. The Capacity Planning Dilemma ⚖️
    * Over-provision → Wasted budget → Finance cuts spending
    * Under-provision → Frequent outages → User complaints
    * There's no way to optimize without predicting the future
🔮 How AI-Driven Forecasting Solves This
Machine learning forecasting models automatically:
* 📊 Predict Future Values: Forecast resource usage 7-90 days ahead
* 📈 Identify Trends: Detect long-term growth patterns (5% monthly increase)
* 🔄 Account for Seasonality: Recognize daily, weekly, monthly cycles
* 🎯 Predict Exhaustion: "Disk will hit 90% in 14 days"
* 💰 Enable Planning: Make data-driven capacity decisions weeks in advance
* 📉 Quantify Uncertainty: Confidence intervals show prediction ranges
Example: Your disk usage is currently at 65%. Traditional monitoring waits until 90% to alert. AI forecasting analyzes the growth trend and predicts:
* 7-day forecast: 72% (safe)
* 14-day forecast: 79% (watch)
* 21-day forecast: 88% (action needed)
* 30-day forecast: 96% (will breach threshold)
Result: You order storage now (21 days of lead time), it arrives in 1 week, you install it with 2 weeks to spare before the threshold breach. Zero user impact ✅

🔧 How to Add Forecasting to Operations: Two Approaches
When you're ready to add AI-driven forecasting to your infrastructure monitoring, you have two main paths:
🏢 Approach 1: Commercial Forecasting Platforms
What They Are:Managed SaaS platforms with built-in time-series forecasting that work "out of the box."
Popular Solutions:
* Datadog Forecast Algorithm: Built-in forecast() function for any metric
* AWS CloudWatch Anomaly Detection: ML-based forecasting for AWS resources
* Dynatrace Davis AI: Predictive baselines and capacity forecasting
* New Relic Applied Intelligence: Baseline predictions and capacity analysis
* Azure Monitor: ML-powered capacity forecasting
* Grafana Cloud Adaptive Metrics: Prophet-based forecasting (subscription)
Pros:
* ✅ Zero ML expertise required - Just enable in UI
* ✅ Instant deployment - Works immediately
* ✅ Managed infrastructure - No model training/maintenance
* ✅ Auto-scaling integration - Forecasts trigger scaling actions
* ✅ Professional support - Vendor handles issues
Cons:
* ❌ Cost - $100-1000+ per month depending on metrics
* ❌ Vendor lock-in - Difficult to migrate forecasting workflows
* ❌ Limited customization - Can't modify forecast algorithms or parameters
* ❌ Black box - Don't understand how predictions are made
* ❌ Data residency - Metrics may leave your infrastructure
Best For:
* Organizations with budget for commercial tools
* Teams without data science expertise
* Fast time-to-value requirements
* Cloud-native environments (AWS, Azure, GCP)

🛠️ Approach 2: DIY Forecasting with Open-Source Tools (This Lab!)
What It Is:Build your own forecasting system using open-source time-series ML libraries.
Technology Stack:
* ML Framework: Facebook Prophet (Python)
* Algorithm: Additive time-series model with trend + seasonality
* Data Source: Prometheus (metrics database)
* Visualization: Grafana (dashboards + forecast overlays)
* Orchestration: Python scripts + cron jobs + Docker
Pros:
* ✅ Zero licensing costs - 100% open source
* ✅ Full control - Customize algorithms, features, forecast horizons
* ✅ Transparency - Understand exactly how predictions work
* ✅ No vendor lock-in - Run anywhere (on-prem, cloud, edge)
* ✅ Data privacy - All predictions stay in your infrastructure
* ✅ Learning opportunity - Master time-series forecasting fundamentals
* ✅ Extensible - Add custom seasonality, external regressors, multi-metric models
Cons:
* ❌ Requires ML knowledge - Need to understand Prophet, time-series concepts
* ❌ More setup time - Write scripts, train models, validate accuracy
* ❌ Ongoing maintenance - You handle retraining, model updates, drift detection
* ❌ No vendor support - Community support only
Best For:
* Organizations wanting to learn forecasting concepts
* Teams with Python skills
* Budget-constrained projects
* Data-sensitive environments requiring on-premises deployment
* Companies wanting deep customization (custom seasonality, holidays, regressors)

⚖️ Which Approach Should You Choose?
Criteria	Commercial Tools	DIY Open-Source
Budget	High ($1000s/year per team)	Low (infrastructure only)
Time to Deploy	Hours	Days-Weeks
ML Expertise Required	None	Moderate (time-series, Prophet)
Customization	Limited	Unlimited
Data Privacy	Third-party	Full control
Learning Value	Low	High
Maintenance	Vendor-managed	Self-managed
Forecast Horizons	Preset (7-30 days)	Customizable (1-365+ days)
Hybrid Approach 🌟:Many organizations use both:
* Commercial tools for critical production systems (24/7 support, faster deployment)
* DIY forecasting for cost-sensitive projects, R&D, and deep customization needs

🎯 What This Lab Teaches: The DIY Approach
In this lab, you'll build a production-ready forecasting system from scratch using:
🧰 The Technology Stack
1. Facebook Prophet (Python Library)
    * Open-source forecasting library by Facebook's Data Science team
    * Used at scale: Facebook, Uber, Airbnb, Microsoft
    * Designed for business time-series with strong seasonal patterns
    * Handles missing data, outliers, and trend changes automatically
2. Additive Time-Series Model
    * How it works: Decomposes metrics into trend + seasonality + holidays + noise
    * Formula: y(t) = g(t) + s(t) + h(t) + ε(t)
        * g(t): Trend (long-term growth/decline)
        * s(t): Seasonality (daily, weekly, yearly cycles)
        * h(t): Holiday effects (special events)
        * ε(t): Error term (random noise)
    * Why it's powerful: Interpretable components, handles missing data, provides uncertainty intervals
3. Prometheus + Grafana
    * Prometheus: Your existing time-series database
    * Grafana: Visualization platform for forecast dashboards
    * Integration: Python scripts query Prometheus, train models, generate forecasts
📚 What You'll Build
By the end of this lab, you'll have:
✅ Trained forecasting models for CPU, memory, and disk usage✅ Python scripts for training models and generating predictions✅ Automated workflow for continuous forecasting✅ Capacity planning reports predicting when resources will be exhausted✅ Production-ready code you can deploy in your own infrastructure
🎓 Skills You'll Gain
* Python forecasting development: Write production forecasting code
* Prophet mastery: Use industry-standard time-series forecasting library
* Time-series decomposition: Understand trend, seasonality, noise
* Model training: Train supervised forecasting models on historical data
* Future prediction: Generate forecasts with confidence intervals
* Capacity planning: Predict resource exhaustion dates
* Forecast interpretation: Understand yhat, yhat_lower, yhat_upper
This is the same approach used by:
* Google SRE teams (capacity planning for global infrastructure)
* Netflix (predictive scaling for streaming demand)
* Uber (forecasting ride demand for fleet optimization)
* Airbnb (predicting booking patterns for host recommendations)

🔧 What You'll Learn
🛠️ Technical Skills
* 🐍 Python Forecasting Development: Write production forecasting code with Prophet
* 📈 Time-Series Modeling: Train additive models with trend + seasonality
* 🔄 Model Training: Fit Prophet models on historical Prometheus data
* 🔮 Future Prediction: Generate 7-90 day forecasts with confidence intervals
* 📊 Capacity Planning: Predict when CPU, memory, disk will be exhausted
* ⚙️ Model Persistence: Save/Load trained models for continuous forecasting
* 🎯 Prometheus Integration: Query time-series data programmatically
* 📉 Forecast Visualization: Plot forecasts alongside historical actuals
🧠 Conceptual Understanding
* 📊 Time-Series Components: Trend, seasonality, noise, and their interactions
* 🔄 Supervised Forecasting: Using historical data to predict future values
* 📈 Additive vs. Multiplicative Models: When to use each decomposition type
* 🎯 Confidence Intervals: Quantifying forecast uncertainty (yhat_lower, yhat_upper)
* 🌍 Seasonality Patterns: Daily cycles, weekly patterns, monthly trends
* ⚖️ Forecast Horizons: Trade-offs between prediction distance and accuracy
* 🤖 When to Forecast: Suitable metrics (trending) vs. unsuitable (random)

🎬 What You'll Do in This Lab
🗺️ The Lab Journey
Task 1: Set up Python Forecasting Environment 🐍
* Install Python 3.12, pip, and venv on Ubuntu 24.04
* Create isolated virtual environment for forecasting packages
* Install Prophet, pandas, numpy, matplotlib, prometheus-api-client
* Verify Prophet environment is ready
Task 2: Access Pre-Built Monitoring Dashboard 📊
* Log in to Grafana (already configured with Prometheus datasource)
* Explore the Node Health Monitor dashboard
* View 4 key metrics: CPU, Memory, Disk, Network
* Understand which metrics are suitable for forecasting
Task 3: Train Prophet Forecasting Models 🤖
* Run Python training script (train_forecasting_model.py)
* Fetch 1 hour of metrics at 30-second intervals (memory-optimized for lab)
* Train Prophet models for CPU, memory, and disk usage
* Lab configuration: logistic growth for % metrics (bounded 0-100%), no seasonality
* Production configuration: logistic/linear growth with daily/weekly seasonality
* Prevents impossible values (negative CPU, >100% disk)
* Save trained models to disk (cpu_usage_forecast_model.pkl, etc.)
Task 4: Generate Forecasts and Predict Capacity 📈
* Run Python forecasting script (forecast_metrics.py)
* Load trained models from disk
* Choose forecast horizon: 7, 14, or 30 days
* Generate predictions with 95% confidence intervals
* Predict when thresholds will be breached
* View capacity planning recommendations
Task 5: Interpret Forecasts for Business Decisions 🎯
* Understand yhat (point prediction), yhat_lower, yhat_upper (confidence bounds)
* Learn when to act on forecasts (upper bound breaches threshold)
* Compare short-term (7 days) vs. long-term (30 days) accuracy
* Understand trade-offs and production considerations
🛠️ Hands-On Activities
You'll actively:
1. 🐍 Set Up Forecasting Environment: Install Prophet and dependencies
2. 📊 Explore Metrics: View Grafana dashboard with historical data
3. 🤖 Train Models: Run training script on CPU, memory, disk metrics
4. 📈 Generate Forecasts: Predict 7-30 days into the future
5. 🔬 Analyze Predictions: Interpret confidence intervals and trends
6. ⚖️ Make Decisions: Practice capacity planning based on forecasts

🎯 Skills You'll Develop
🛠️ Technical Skills
* 🐍 Python Time-Series Programming: Write production forecasting workflows
* 📈 Prophet Implementation: Train and deploy Facebook's forecasting library
* 🔮 Forecast Generation: Create 7-90 day predictions with confidence intervals
* ⚙️ Model Persistence: Save/Load models with pickle for continuous deployment
* 📊 Prometheus API Integration: Query historical metrics programmatically
* 🔔 Capacity Planning: Predict resource exhaustion dates mathematically
* 🎯 Forecast Interpretation: Understand yhat, trend, seasonality components
🧠 Conceptual Skills
* 🏗️ DIY Forecasting Architecture: Build end-to-end forecasting workflows
* 📊 Time-Series Algorithms: Understand how Prophet decomposes trends and seasonality
* 🔄 Supervised Learning: Use historical data to train predictive models
* ⚠️ Production Trade-offs: DIY vs. commercial tools, accuracy vs. speed
* 🤖 Forecasting Integration Patterns: Connect forecasting to existing monitoring stacks

🌍 Real-World Context
🏢 Industry Adoption
Companies using AI-driven forecasting for operations:
* Google: SRE teams forecast capacity needs months in advance for global infrastructure
* Netflix: Forecasts streaming demand to pre-scale capacity before peak hours
* Uber: Predicts ride demand to optimize fleet allocation across cities
* Airbnb: Forecasts booking patterns for dynamic pricing and host recommendations
* AWS: CloudWatch Anomaly Detection includes forecasting for capacity planning
* Microsoft Azure: Azure Monitor provides ML-based capacity forecasting
📈 Why Organizations Invest in This
Cost Savings 💰:
* Reduce emergency procurement costs by 60-80% (no rush orders)
* Optimize resource utilization by 30-50% (right-size capacity)
* Cut over-provisioning waste by 40-60% (forecast-driven allocation)
Operational Benefits 🚀:
* Prevent capacity-related outages (predict exhaustion weeks ahead)
* Enable data-driven infrastructure planning (replace guesswork)
* Reduce on-call burden (proactive vs. reactive capacity management)
Business Impact 📊:
* Improve SLA compliance (prevent capacity-related incidents)
* Accelerate growth planning (forecast infrastructure needs for new markets)
* Justify budget requests (show CFO data-driven capacity forecasts)

🎓 Success Outcomes
By completing this lab, you will be able to:
✅ Explain how forecasting differs from anomaly detection and static alerts✅ Install Python forecasting environment with Prophet and dependencies✅ Write Python code to train Prophet models on time-series data✅ Train forecasting models on Prometheus metrics (CPU, memory, disk)✅ Generate 7-90 day forecasts with confidence intervals✅ Interpret yhat, yhat_lower, yhat_upper, trend, and seasonality components✅ Predict when resources will be exhausted (capacity planning)✅ Articulate when to use DIY forecasting vs. commercial tools✅ Evaluate forecast accuracy and understand limitations✅ Deploy production-ready forecasting workflows in your infrastructure✅ Compare short-term vs. long-term forecast accuracy trade-offs✅ Make data-driven capacity planning decisions based on predictions

🗺️ Course Progression
This lab is Module 5 of five in the AIOps Foundations course:
1. 🎯 AI in AIOps: Data to Decisions ✅ (Completed)
    * Launched monitoring stack, understood AIOps pyramid
2. 📊 Collecting the Data Fuel ✅ (Completed)
    * Configured Prometheus, collected high-quality metrics
3. 🔍 Basic Analysis with PromQL ✅ (Completed)
    * Analyzed metrics, created alerts, understood threshold limitations
4. 🤖 AI-Powered Anomaly Detection ✅ (Completed)
    * Deployed ML for intelligent anomaly detection
    * Learned IsolationForest for unsupervised detection
5. 🔮 AI-Driven Forecasting ← YOU ARE HERE! 🎯 (Final Module)
    * Predict future resource usage with Prophet
    * Master proactive capacity planning
After this lab 🎓, you'll have completed the entire AIOps Foundations course and mastered the AI-Driven Insights layer of the AIOps pyramid! You'll be ready to implement both detective (anomaly detection) and predictive (forecasting) monitoring in production—skills that transform operations from reactive firefighting to proactive planning.

🚀 Let's Begin!
Ready to predict the future and master proactive operations? Click "Start Lab" to deploy your first AI-driven forecasting workflow and experience the power of predictive infrastructure management.
Remember 💡: The best operations teams don't just react to problems or detect them early—they prevent them entirely by predicting the future. Let's make your monitoring truly proactive!
Good luck, and enjoy the lab! 🎉✨
AI-Driven Forecasting for Proactive Operations
Module 5: Predict the Future Before Problems Occur
🎯 What You'll Accomplish
In this lab, you'll train and deploy Prophet time-series forecasting models to predict future resource usage. You'll move beyond reactive alerts and anomaly detection to proactive capacity planning that prevents issues before they impact users.
By the end, you'll understand how AI forecasting transforms operations from reactive to predictive—enabling you to plan infrastructure changes weeks in advance.
📚 The Complete AIOps Journey
You've built your way through the AIOps pyramid:
⚡
3. Intelligent Actions
← (Future: Auto-remediation)
🧠
2. AI-Driven Insights
(Anomaly Detection, Forecasting)
← 🎯 YOU ARE HERE! (Module 4 and 5)
📊
1. High-Quality Data
← ✅ (Modules 1, 2, and 3)
You've mastered data collection (Module 2), PromQL analysis (Module 3), and anomaly detection (Module 4). Now you'll add predictive capabilities to complete your AIOps skillset.
🚀 Why Forecasting Matters
Traditional Monitoring (Reactive):
* ❌ Disk hits 95% → Alert fires → Emergency response
* ❌ Memory exhausted → Users impacted → Scramble to add RAM
* ❌ Constant firefighting, always behind the curve
AI Forecasting (Proactive):
* ✅ Predict disk full in 14 days → Order storage now
* ✅ Forecast memory growth → Plan capacity expansion
* ✅ Prevent issues before they occur, stay ahead of problems
🎓 Ready to predict the future?
Let's deploy AI-powered forecasting for proactive operations!



Set up Python Environment & Install Forecasting Packages
📝 What to Do
Before we can train forecasting models, we need to install Python 3.12, pip, and specialized time-series libraries including Prophet (Facebook's forecasting library). During installation, Prometheus will collect historical metrics in the background!
Step 1: Update package repository (Ubuntu 24.04)
apt update
📋
Step 2: Install Python 3.12 venv and pip
apt install -y python3.12-venv python3-pip
📋
Step 3: Navigate to the scripts directory and create a virtual environment
cd /root/monitoring/scripts
📋
python3 -m venv venv
📋
Step 4: Activate the virtual environment
source /root/monitoring/scripts/venv/bin/activate
📋
Step 5: Upgrade pip to latest version
pip install --upgrade pip
📋
Step 6: Install forecasting packages from requirements.txt (this may take 3-5 minutes)
pip install -r /root/monitoring/scripts/requirements.txt
cat requirements.txt 
prophet==1.1.5
cmdstanpy==1.2.0
pandas==2.1.3
numpy==1.26.2
matplotlib==3.8.2
prometheus-api-client==0.5.3
plotly==5.18.0

📋
Step 7: Verify installation
python3 -c "import prophet, pandas, numpy, matplotlib, cmdstanpy, prometheus_api_client, plotly; print('✅ All packages installed successfully')"
📋
📦 What Each Package Does
prophet (1.1.5):pray =phet
Facebook's robust forecasting library designed for time-series with strong seasonal patterns—automatically detects trends, daily/weekly cycles, and handles missing data
pandas (2.1.3):
Essential for time-series data manipulation, resampling, and feature engineering—Prophet requires data in pandas DataFrame format
numpy (1.26.2):
Powers mathematical operations behind forecasting algorithms (statistics, linear algebra, etc.)
matplotlib (3.8.2):
Visualization library for plotting forecasts, confidence intervals, and trend components
cmdstanpy (1.2.0): Command-Stan-Pie) is a Python interface for CmdStan. P
Prophet's backend for Stan model compilation and MCMC sampling—required for Prophet model training
prometheus-api-client (0.5.3):
Python client for querying Prometheus—fetches historical metrics data for model training and validation
plotly (5.18.0):
Interactive visualization library for Prophet—enables interactive forecast plots with zoom, pan, and hover tooltips
💡 What You'll Learn
How to set up a complete Python environment for time-series forecasting, understand the specialized libraries for prediction, and prepare your system for production-ready AI forecasting.
About Your Pre-Built Dashboard
✨ What's Already Configured
Your lab environment includes a pre-built Node Health Monitor dashboard with 4 essential panels:
1. CPU Usage (%)
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
2. Memory Available (GB)
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024
3. Disk Usage (%)
(1 - node_filesystem_avail_bytes{fstype=~"ext4|xfs|btrfs"} / node_filesystem_size_bytes{fstype=~"ext4|xfs|btrfs"}) * 100
4. Network Traffic (MB/s)
RX (Receive):
rate(node_network_receive_bytes_total[5m]) / 1024 / 1024
TX (Transmit):
rate(node_network_transmit_bytes_total[5m]) / 1024 / 1024
🎯 Why These Metrics Matter for Forecasting
These four metrics are the golden signals for capacity planning:
* CPU Usage: Shows compute resource trends over time
* Memory: Reveals memory growth patterns and potential leaks
* Disk: Tracks storage consumption (filters for real filesystems)
* Network: Indicates traffic patterns and bandwidth needs
Your Prophet model will learn the historical trends and seasonal patterns from these metrics to predict future values!



How AI Forecasting Enables Proactive Operations
🎯 The Shift from Reactive to Predictive
Traditional monitoring is reactive—you wait for thresholds to breach, then respond:
❌ Reactive Monitoring:
   1. Set rule: "Alert if disk > 90%"
   2. Disk hits 91%
   3. Alert fires
   4. Emergency storage order (3-5 day delivery)
   5. Service degraded while waiting
AI forecasting is predictive—it predicts issues weeks in advance:
✅ Predictive Forecasting:
   1. Model learns: "Disk grows 0.5% per day"
   2. Forecast: "90% full in 28 days"
   3. Plan storage order NOW
   4. Storage arrives in time
   5. Capacity added proactively—no impact
🧠 What Makes Forecasting Powerful
1. Trend Detection
Identifies long-term growth or decline: "Disk usage increasing 2GB per week" → Plan expansion
2. Seasonality Awareness
Understands daily/weekly patterns: "CPU peaks Monday-Friday 9 AM-5 PM" → Don't alert during business hours
3. Confidence Intervals
Quantifies uncertainty: "Disk will be 85-95% full in 30 days (90% confidence)" → Risk assessment
4. Weeks of Lead Time
Early warnings enable planned actions: Order hardware, schedule maintenance, negotiate budgets
📈 Real-World Business Impact
Organizations using AI forecasting report:
* 40-60% reduction in unplanned capacity issues
* 30-50% cost savings from optimized resource allocation
* 70-90% improvement in SLA compliance
* 50-70% faster infrastructure decision-making
🎓 What You'll Experience
In the next tasks, you'll train Prophet forecasting models that predict resource usage 7-30 days into the future. You'll see how forecasting transforms operations from reactive firefighting to proactive planning!



rain Forecasting Models
✅
Perfect Timing!
By completing Tasks 1 & 2 (package installation + dashboard exploration), Prometheus has now collected sufficient historical metrics—ideal for training! The script will verify data availability.
📝 What to Do
Now, you'll train your first forecasting models! The training script will fetch CPU, memory, and disk metrics from Prometheus and teach Prophet what "normal" growth looks like.
Run the training script:
python3 /root/monitoring/scripts/train_forecasting_model.py
📋
What the script does:
* Connects to Prometheus and fetches 1 hour of data at 30-second intervals (lab-optimized)
* Requires minimum 20 samples per metric (10 minutes of data)
* Trains Prophet models on CPU, memory, and disk metrics
* Detects trend (growing/declining/stable)
* Lab config: logistic growth for % metrics (CPU/Disk bounded 0-100%), linear growth for Memory (GB), no seasonality (insufficient data)
* Production: enable daily/weekly seasonality with 2+ weeks data
* Saves trained models to /root/monitoring/forecasting_models/*.pkl
💡 Tip: Training takes 1-2 minutes. Watch for "Model trained successfully" messages.
🧠 Understanding the Training Process
Prophet Model Components:
Prophet decomposes the time-series into:
* g(t) = Trend component (long-term growth)
* s(t) = Seasonality component (daily/weekly patterns)
* h(t) = Holiday effects (optional)
* ε(t) = Error/noise term
Output:
Three trained models saved as .pkl files, ready to generate forecasts!
💡 What You'll Learn
How to train time-series forecasting models on real infrastructure metrics, how Prophet learns trends and seasonality, and how to save models for future predictions.




Verify that the CPU forecasting model was created


Verify that the disk forecasting model was created


Verify that the memory forecasting model was created

python3 /root/monitoring/scripts/train_forecasting_model.py

======================================================================
🤖 AI-Driven Forecasting - Model Training
Module 5: AIOps Foundations
======================================================================

🔌 Connecting to Prometheus at http://localhost:9090...
✅ Connected to Prometheus successfully


----------------------------------------------------------------------
📊 Fetching CPU Usage (%) data...
⚠️  Insufficient data for CPU Usage (%): 10 points
    (Need at least 20 points)
    💡 Tip: Wait longer or check Prometheus is collecting metrics

----------------------------------------------------------------------
📊 Fetching Memory Available (GB) data...
⚠️  Insufficient data for Memory Available (GB): 10 points
    (Need at least 20 points)
    💡 Tip: Wait longer or check Prometheus is collecting metrics

----------------------------------------------------------------------
📊 Fetching Disk Usage (%) data...
⚠️  Insufficient data for Disk Usage (%): 10 points
    (Need at least 20 points)
    💡 Tip: Wait longer or check Prometheus is collecting metrics

======================================================================
📊 Training Summary
======================================================================

⚠️  Failed to train 3 model(s):
   • CPU Usage (%)
   • Memory Available (GB)
   • Disk Usage (%)

💡 Common issues:
   - Insufficient historical data (need 20+ points)
   - Prometheus not collecting metrics
   - Data quality issues (all NaN values)

   Try waiting longer or check: docker compose logs prometheus

❌ No models were trained successfully
   Please resolve the issues above and try again

~/monitoring/scripts ✖ cat train_forecasting_model.py 
#!/usr/bin/env python3
"""
AI-Driven Forecasting - Model Training Script
Module 5: AIOps Foundations

This script trains Prophet time-series forecasting models on historical
metrics from Prometheus. It learns trends and seasonal patterns to enable
proactive capacity planning.
"""

import os
import sys
from datetime import datetime, timedelta
import warnings
import logging

# Suppress warnings and logging
warnings.filterwarnings('ignore')
logging.getLogger('prophet').setLevel(logging.ERROR)
logging.getLogger('cmdstanpy').setLevel(logging.ERROR)

try:
    import pandas as pd
    import numpy as np
    from prometheus_api_client import PrometheusConnect
    import pickle

    # Import Prophet and let it initialize cmdstan
    from prophet import Prophet

except ImportError as e:
    print(f"❌ Error: Missing required package: {e}")
    print("\n💡 Please install packages:")
    print("   pip install -r requirements.txt")
    sys.exit(1)


# Configuration
PROMETHEUS_URL = "http://localhost:9090"
MODEL_DIR = "/root/monitoring/forecasting_models"
TRAINING_HOURS = 1  # Use last 1 hour of data for training (or all available data)
MIN_DATA_POINTS = 20  # Minimum data points required for training (20 * 30s = 10 minutes)

# Metrics to forecast
METRICS_CONFIG = {
    'cpu_usage': {
        'query': '100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)',
        'name': 'CPU Usage (%)',
        'threshold': 80,  # Alert if forecast exceeds this
        'unit': '%'
    },
    'memory_available': {
        'query': 'node_memory_MemAvailable_bytes / 1024 / 1024 / 1024',
        'name': 'Memory Available (GB)',
        'threshold': 3,  # Alert if forecast drops below this
        'unit': 'GB',
        'inverse': True  # Lower values are worse
    },
    'disk_usage': {
        'query': '(1 - node_filesystem_avail_bytes{fstype=~"ext4|xfs|btrfs"} / node_filesystem_size_bytes{fstype=~"ext4|xfs|btrfs"}) * 100',
        'name': 'Disk Usage (%)',
        'threshold': 90,  # Alert if forecast exceeds this
        'unit': '%'
    }
}


def print_header():
    """Print script header."""
    print("\n" + "="*70)
    print("🤖 AI-Driven Forecasting - Model Training")
    print("Module 5: AIOps Foundations")
    print("="*70 + "\n")


def connect_to_prometheus():
    """Connect to Prometheus API."""
    try:
        print(f"🔌 Connecting to Prometheus at {PROMETHEUS_URL}...")
        prom = PrometheusConnect(url=PROMETHEUS_URL, disable_ssl=True)

        # Test connection
        prom.check_prometheus_connection()
        print("✅ Connected to Prometheus successfully\n")
        return prom
    except Exception as e:
        print(f"❌ Error connecting to Prometheus: {e}")
        print("💡 Make sure Prometheus is running: docker compose ps")
        sys.exit(1)


def fetch_metric_data(prom, metric_name, query, hours=1):
    """Fetch historical metric data from Prometheus."""
    try:
        print(f"📊 Fetching {metric_name} data...")

        # Calculate time range
        end_time = datetime.now()
        start_time = end_time - timedelta(hours=hours)

        # Query Prometheus
        # Use 30-second step to reduce data points and memory usage
        # (10s = 360 points/hour = high memory, 30s = 120 points/hour = lower memory)
        result = prom.custom_query_range(
            query=query,
            start_time=start_time,
            end_time=end_time,
            step='30s'  # 30-second resolution for lab environment
        )

        if not result or len(result) == 0:
            print(f"⚠️  No data returned for {metric_name}")
            return None

        # Extract values
        values = result[0]['values']

        if len(values) < MIN_DATA_POINTS:
            print(f"⚠️  Insufficient data for {metric_name}: {len(values)} points")
            print(f"    (Need at least {MIN_DATA_POINTS} points)")
            print(f"    💡 Tip: Wait longer or check Prometheus is collecting metrics")
            return None

        # Convert to DataFrame
        df = pd.DataFrame(values, columns=['timestamp', 'value'])
        df['timestamp'] = pd.to_datetime(df['timestamp'], unit='s')
        df['value'] = pd.to_numeric(df['value'], errors='coerce')

        # Remove NaN values
        df = df.dropna()

        if len(df) < MIN_DATA_POINTS:
            print(f"⚠️  Insufficient valid data after cleaning: {len(df)} points")
            return None

        print(f"✅ Fetched {len(df)} data points for {metric_name}")
        print(f"   Time range: {df['timestamp'].min()} to {df['timestamp'].max()}")
        print(f"   Current value: {df['value'].iloc[-1]:.2f}")
        print(f"   Mean: {df['value'].mean():.2f}, Std: {df['value'].std():.2f}")

        # Warning for lab environment with limited data
        if len(df) < 500:
            data_hours = len(df) * 30 / 3600  # 30-second intervals
            print(f"\n⚠️  Lab Environment Note: Only {len(df)} data points available (~{data_hours:.1f} hours of data).")
            print("   Prophet requires 2+ weeks for seasonality learning:")
            print("     • Daily patterns: Need 2+ days of data")
            print("     • Weekly patterns: Need 2+ weeks of data")
            print("     • Strong trend detection: Need 1+ week of stable data")
            print(f"\n   Using simplified model for lab demonstration:")
            print("     • growth='logistic' for %  metrics (bounded 0-100%, prevents impossible values)")
            print("     • growth='linear' for other metrics (minimal trend, very restrictive)")
            print("     • seasonality disabled (insufficient data)")
            print("     • 30-second intervals (reduced memory usage)")
            print("     • 3 changepoints max (detect slight trends without wild extrapolation)")
            print(f"\n   For production: Collect 2+ weeks of data @ 10s intervals, then:")
            print("     • daily_seasonality=True, weekly_seasonality=True")
            print("     • changepoint_prior_scale=0.05 (more flexible trend detection)")
            print("     • n_changepoints=25 (default)")
            print("   Continuing with available data...\n")

        return df

    except Exception as e:
        print(f"❌ Error fetching {metric_name}: {e}")
        return None


def prepare_prophet_data(df, metric_config, metric_key):
    """Convert DataFrame to Prophet format (ds, y) with optional cap/floor."""
    prophet_df = pd.DataFrame({
        'ds': df['timestamp'],
        'y': df['value']
    })

    # For percentage metrics, set cap and floor to prevent impossible values
    if metric_config.get('unit') == '%':
        prophet_df['cap'] = 100.0  # CPU/Disk can't exceed 100%

        # Set realistic floor based on metric type
        if metric_key == 'cpu_usage':
            prophet_df['floor'] = 1.0   # CPU can't be 0% on running system (idle processes)
        else:
            prophet_df['floor'] = 0.0   # Disk can theoretically be 0%

    return prophet_df


def train_prophet_model(df, metric_name, metric_config, metric_key):
    """Train Prophet model on historical data."""
    try:
        print(f"\n🧠 Training forecasting model for {metric_name}...")

        # Prepare data for Prophet
        prophet_df = prepare_prophet_data(df, metric_config, metric_key)

        # Determine growth type based on metric
        # For percentage metrics (CPU, Disk), use logistic growth with bounds
        # For unbounded metrics (Memory GB), use linear growth
        is_percentage = metric_config.get('unit') == '%'
        growth_type = 'logistic' if is_percentage else 'linear'

        # Initialize Prophet model
        # For lab environment with limited data (1 hour), use conservative settings
        # Allow minimal trend detection for educational purposes (see slight changes)
        model = Prophet(
            growth=growth_type,          # Logistic for %, linear for others
            daily_seasonality=False,     # Disable (need 2+ days of data)
            weekly_seasonality=False,    # Disable (need 2+ weeks of data)
            yearly_seasonality=False,    # Disable
            n_changepoints=3,            # Minimal changepoints (detect slight trends)
            changepoint_prior_scale=0.001,  # Very restrictive (prevent wild extrapolation)
            interval_width=0.95,         # 95% confidence interval
            mcmc_samples=0,              # Disable MCMC (use MAP estimation, much lower memory)
            uncertainty_samples=100      # Reduce uncertainty samples (default 1000)
        )

        # Train the model
        print(f"   Training on {len(prophet_df)} data points...")

        try:
            model.fit(prophet_df)
        except AttributeError as e:
            # Handle Prophet 1.1.5 stan_backend AttributeError
            if 'stan_backend' in str(e):
                print(f"   Warning: Prophet stan_backend deprecation issue (continuing anyway)")
                # The model may still be trained despite the error
                pass
            else:
                print(f"❌ Error during model.fit(): {e}")
                import traceback
                traceback.print_exc()
                return None
        except Exception as e:
            print(f"❌ Error during model.fit(): {e}")
            import traceback
            traceback.print_exc()
            return None

        # Verify model was trained successfully
        if not hasattr(model, 'params') or model.params is None:
            print(f"❌ Model training failed for {metric_name}: model.params is None")
            print(f"   This usually means cmdstan is not installed or not working properly")
            print(f"   Try: pip install cmdstan")
            return None

        print(f"✅ Model trained successfully for {metric_name}")

        # Analyze learned components
        data_mean = prophet_df['y'].mean()
        data_std = prophet_df['y'].std()
        data_min = prophet_df['y'].min()
        data_max = prophet_df['y'].max()

        # Calculate simple trend
        data_start = prophet_df['y'].iloc[0]
        data_end = prophet_df['y'].iloc[-1]
        trend = data_end - data_start

        print(f"   Learned baseline: mean={data_mean:.2f}, std={data_std:.2f}")
        print(f"   Value range: [{data_min:.2f}, {data_max:.2f}]")
        print(f"   Observed trend: {trend:+.2f} (from {data_start:.2f} to {data_end:.2f})")
        if is_percentage:
            print(f"   Model type: Logistic growth (bounded 0-100%, prevents impossible values)")
        else:
            print(f"   Model type: Linear growth (minimal, restricted by changepoint_prior=0.001)")

        return model

    except Exception as e:
        print(f"❌ Error training model for {metric_name}: {e}")
        return None


def save_model(model, metric_key):
    """Save trained model to disk."""
    try:
        # Create model directory if it doesn't exist
        os.makedirs(MODEL_DIR, exist_ok=True)

        # Save model
        model_path = os.path.join(MODEL_DIR, f"{metric_key}_forecast_model.pkl")
        with open(model_path, 'wb') as f:
            pickle.dump(model, f)

        print(f"💾 Model saved: {model_path}")
        return model_path

    except Exception as e:
        print(f"❌ Error saving model: {e}")
        return None


def main():
    """Main training workflow."""
    print_header()

    # Connect to Prometheus
    prom = connect_to_prometheus()

    # Track trained models
    trained_models = {}
    failed_metrics = []

    # Train model for each metric
    for metric_key, config in METRICS_CONFIG.items():
        print("\n" + "-"*70)

        # Fetch data
        df = fetch_metric_data(
            prom,
            config['name'],
            config['query'],
            hours=TRAINING_HOURS  # Use last 1 hour (or all available data)
        )

        if df is None:
            failed_metrics.append(metric_key)
            continue

        # Train model
        model = train_prophet_model(df, config['name'], config, metric_key)

        if model is None:
            failed_metrics.append(metric_key)
            continue

        # Save model
        model_path = save_model(model, metric_key)

        if model_path:
            trained_models[metric_key] = {
                'model_path': model_path,
                'name': config['name'],
                'data_points': len(df)
            }

    # Print summary
    print("\n" + "="*70)
    print("📊 Training Summary")
    print("="*70)

    if trained_models:
        print(f"\n✅ Successfully trained {len(trained_models)} model(s):\n")
        for metric_key, info in trained_models.items():
            print(f"   • {info['name']}")
            print(f"     Model: {info['model_path']}")
            print(f"     Training data: {info['data_points']} points")

    if failed_metrics:
        print(f"\n⚠️  Failed to train {len(failed_metrics)} model(s):")
        for metric_key in failed_metrics:
            print(f"   • {METRICS_CONFIG[metric_key]['name']}")
        print(f"\n💡 Common issues:")
        print(f"   - Insufficient historical data (need {MIN_DATA_POINTS}+ points)")
        print(f"   - Prometheus not collecting metrics")
        print(f"   - Data quality issues (all NaN values)")
        print(f"\n   Try waiting longer or check: docker compose logs prometheus")

    if trained_models:
        print("\n✅ Models are ready for forecasting!")
        print("\n🚀 Next step: Generate forecasts")
        print("   python3 /root/monitoring/scripts/forecast_metrics.py")
    else:
        print("\n❌ No models were trained successfully")
        print("   Please resolve the issues above and try again")
        sys.exit(1)

    print("\n" + "="*70 + "\n")




if __name__ == "__main__":
    main()

~/monitoring/scripts ➜  



Prophet decomposes time-series into components using the formula: Y(t) = g(t) + s(t) + h(t) + ε(t). What does g(t) represent?


Task 4: Generate and Analyze Forecasts
📝 What to Do
Now that your models are trained, it's time to generate forecasts and analyze future resource trends. The forecast script will:
* Load your trained models
* Generate predictions for the specified horizon (7/14/30 days)
* Calculate confidence intervals (95% upper/lower bounds)
* Predict when thresholds will be breached
* Provide actionable capacity planning recommendations
🚀 Run the Forecasting Script
Command:
python3 /root/monitoring/scripts/forecast_metrics.py
📋
What you'll be prompted for:
* Forecast Horizon: Choose 7, 14, or 30 days (or custom)
* Recommendation: Start with 7 days for this lab (shorter horizon = better accuracy)
⚠️ Important: Lab Environment Limitations
This lab environment collects only ~1 hour of training data (instead of the 2+ weeks needed for production). This means:
* Forecasts may show limited variation or extrapolate short-term trends unrealistically
* Predictions won't capture daily/weekly patterns (insufficient data for seasonality)
* This is expected and demonstrates why data quality matters in forecasting!
💡 To see forecasts change: Wait 10-15 minutes, retrain the model, then forecast again. You'll see predictions update as more data is collected!
📊 What to Look For in Output
* Trend Analysis: Is the metric increasing, decreasing, or stable?
* Confidence Intervals: The range of likely values (yhat_lower to yhat_upper)
* Threshold Predictions: When will CPU hit 80%? When will disk reach 90%?
* Recommendations: Actionable steps based on forecasts
💡 Understanding the Output
CPU Usage Forecast:
  Current: 45.2%
  7-day prediction: 52.8% (range: 48.1% - 57.5%)
  Trend: ↗ Increasing (+7.6% over 7 days, +1.1%/day)
  Status: ✅ CPU Usage will not exceed 80% within 7 days
  Recommendation: Monitor trend, no immediate action needed
This tells you: CPU is trending upwardand projected to reach ~53% in 7 days (with a 95% confidence between 48-58%), but it will not breach the 80% threshold. No immediate action required—continue monitoring!
✨ Once you see forecast output with recommendations, you're done!
The script will show detailed predictions for CPU, Memory, and Disk usage.
python3 /root/monitoring/scripts/train_forecasting_model.py

======================================================================
🤖 AI-Driven Forecasting - Model Training
Module 5: AIOps Foundations
======================================================================

🔌 Connecting to Prometheus at http://localhost:9090...
✅ Connected to Prometheus successfully


----------------------------------------------------------------------
📊 Fetching CPU Usage (%) data...
✅ Fetched 22 data points for CPU Usage (%)
   Time range: 2026-02-15 15:44:24 to 2026-02-15 15:54:54
   Current value: 11.13
   Mean: 32.74, Std: 27.56

⚠️  Lab Environment Note: Only 22 data points available (~0.2 hours of data).
   Prophet requires 2+ weeks for seasonality learning:
     • Daily patterns: Need 2+ days of data
     • Weekly patterns: Need 2+ weeks of data
     • Strong trend detection: Need 1+ week of stable data

   Using simplified model for lab demonstration:
     • growth='logistic' for %  metrics (bounded 0-100%, prevents impossible values)
     • growth='linear' for other metrics (minimal trend, very restrictive)
     • seasonality disabled (insufficient data)
     • 30-second intervals (reduced memory usage)
     • 3 changepoints max (detect slight trends without wild extrapolation)

   For production: Collect 2+ weeks of data @ 10s intervals, then:
     • daily_seasonality=True, weekly_seasonality=True
     • changepoint_prior_scale=0.05 (more flexible trend detection)
     • n_changepoints=25 (default)
   Continuing with available data...


🧠 Training forecasting model for CPU Usage (%)...
   Training on 22 data points...
15:54:54 - cmdstanpy - INFO - Chain [1] start processing
15:54:54 - cmdstanpy - INFO - Chain [1] done processing
✅ Model trained successfully for CPU Usage (%)
   Learned baseline: mean=32.74, std=27.56
   Value range: [11.13, 93.80]
   Observed trend: -82.66 (from 93.80 to 11.13)
   Model type: Logistic growth (bounded 0-100%, prevents impossible values)
💾 Model saved: /root/monitoring/forecasting_models/cpu_usage_forecast_model.pkl

----------------------------------------------------------------------
📊 Fetching Memory Available (GB) data...
✅ Fetched 22 data points for Memory Available (GB)
   Time range: 2026-02-15 15:44:24 to 2026-02-15 15:54:54
   Current value: 50.11
   Mean: 49.99, Std: 0.15

⚠️  Lab Environment Note: Only 22 data points available (~0.2 hours of data).
   Prophet requires 2+ weeks for seasonality learning:
     • Daily patterns: Need 2+ days of data
     • Weekly patterns: Need 2+ weeks of data
     • Strong trend detection: Need 1+ week of stable data

   Using simplified model for lab demonstration:
     • growth='logistic' for %  metrics (bounded 0-100%, prevents impossible values)
     • growth='linear' for other metrics (minimal trend, very restrictive)
     • seasonality disabled (insufficient data)
     • 30-second intervals (reduced memory usage)
     • 3 changepoints max (detect slight trends without wild extrapolation)

   For production: Collect 2+ weeks of data @ 10s intervals, then:
     • daily_seasonality=True, weekly_seasonality=True
     • changepoint_prior_scale=0.05 (more flexible trend detection)
     • n_changepoints=25 (default)
   Continuing with available data...


🧠 Training forecasting model for Memory Available (GB)...
   Training on 22 data points...
15:54:54 - cmdstanpy - INFO - Chain [1] start processing
15:54:54 - cmdstanpy - INFO - Chain [1] done processing
✅ Model trained successfully for Memory Available (GB)
   Learned baseline: mean=49.99, std=0.15
   Value range: [49.70, 50.32]
   Observed trend: +0.10 (from 50.01 to 50.11)
   Model type: Linear growth (minimal, restricted by changepoint_prior=0.001)
💾 Model saved: /root/monitoring/forecasting_models/memory_available_forecast_model.pkl

----------------------------------------------------------------------
📊 Fetching Disk Usage (%) data...
✅ Fetched 22 data points for Disk Usage (%)
   Time range: 2026-02-15 15:44:24 to 2026-02-15 15:54:54
   Current value: 51.86
   Mean: 51.86, Std: 0.11

⚠️  Lab Environment Note: Only 22 data points available (~0.2 hours of data).
   Prophet requires 2+ weeks for seasonality learning:
     • Daily patterns: Need 2+ days of data
     • Weekly patterns: Need 2+ weeks of data
     • Strong trend detection: Need 1+ week of stable data

   Using simplified model for lab demonstration:
     • growth='logistic' for %  metrics (bounded 0-100%, prevents impossible values)
     • growth='linear' for other metrics (minimal trend, very restrictive)
     • seasonality disabled (insufficient data)
     • 30-second intervals (reduced memory usage)
     • 3 changepoints max (detect slight trends without wild extrapolation)

   For production: Collect 2+ weeks of data @ 10s intervals, then:
     • daily_seasonality=True, weekly_seasonality=True
     • changepoint_prior_scale=0.05 (more flexible trend detection)
     • n_changepoints=25 (default)
   Continuing with available data...


🧠 Training forecasting model for Disk Usage (%)...
   Training on 22 data points...
15:54:54 - cmdstanpy - INFO - Chain [1] start processing
15:54:54 - cmdstanpy - INFO - Chain [1] done processing
✅ Model trained successfully for Disk Usage (%)
   Learned baseline: mean=51.86, std=0.11
   Value range: [51.49, 52.01]
   Observed trend: +0.38 (from 51.49 to 51.86)
   Model type: Logistic growth (bounded 0-100%, prevents impossible values)
💾 Model saved: /root/monitoring/forecasting_models/disk_usage_forecast_model.pkl

======================================================================
📊 Training Summary
======================================================================

✅ Successfully trained 3 model(s):

   • CPU Usage (%)
     Model: /root/monitoring/forecasting_models/cpu_usage_forecast_model.pkl
     Training data: 22 points
   • Memory Available (GB)
     Model: /root/monitoring/forecasting_models/memory_available_forecast_model.pkl
     Training data: 22 points
   • Disk Usage (%)
     Model: /root/monitoring/forecasting_models/disk_usage_forecast_model.pkl
     Training data: 22 points

✅ Models are ready for forecasting!

🚀 Next step: Generate forecasts
   python3 /root/monitoring/scripts/forecast_metrics.py

======================================================================


 


