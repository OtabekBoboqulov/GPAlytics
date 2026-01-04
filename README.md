# GPAlytics - GPA Calculator

A modern, responsive web application that predicts university students' Grade Point Average (GPA) based on sleep patterns, study habits, and lifestyle factors. Built using research findings from "The Effect of Sleep Duration on University Students' Academic Performance."

![GPAlytics Logo](icon.png)

## 📋 Table of Contents

- [Features](#features)
- [Research Background](#research-background)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Responsive Design](#responsive-design)
- [Limitations](#limitations)
- [Installation](#installation)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Core Functionality
- **GPA Prediction**: Calculate predicted GPA based on multiple lifestyle factors
- **Research-Based Formula**: Uses statistical regression models from academic research
- **Real-time Validation**: Input validation with helpful error messages
- **Optional Variables**: Supports calculations with or without self-academic satisfaction

### User Experience
- **Modern UI Design**: Clean, intuitive interface with university-themed design
- **Dark/Light Theme**: Automatic theme detection based on browser preferences with manual toggle
- **Responsive Layout**: Fully responsive design for all screen sizes (desktop, tablet, mobile)
- **Warning Modal**: Displays research limitations and provides access to full research paper
- **Visual Feedback**: Smooth animations and transitions throughout the application

### Input Variables
1. **Daily Study Hours** (0-8 hours)
2. **Daily Screen Time** (1-24 hours)
3. **Sleep Quality** (1-5 scale: Poor to Excellent)
4. **Stress Level** (1-5 scale: Low to Very High)
5. **Sleep Hours** (2-10 hours)
6. **Academic Satisfaction** (Optional, 1-5 scale)

## 🔬 Research Background

This application is based on research conducted by **Otabek Boboqulov** from Millat Umidi University, Information Technologies Faculty. The study examined the relationship between sleep duration, lifestyle factors, and academic performance among 112 university students aged 17-25.

### Key Findings
- Sleep quality emerged as the strongest predictor of GPA (coefficient: 0.057)
- Sleep duration alone showed virtually no correlation with GPA (r = -0.005)
- The multiple regression model explains 5.9% of GPA variance
- Screen time showed the strongest negative correlation with GPA

### Research Paper
The full research paper is included in this repository: `The Effect of Sleep Duration on University Students Academic Performance.pdf`

## 🎯 How It Works

The application uses two regression formulas:

### Formula 1: Without Academic Satisfaction
```
GPA = 4.23 + 0.042 × Study Hours - 0.032 × Screen Time + 0.057 × Sleep Quality 
      - 0.014 × Stress Level - 0.017 × Sleep Hours
```

### Formula 2: With Academic Satisfaction
```
GPA = 3.693 - 0.009 × Study Hours - 0.02 × Screen Time + 0.032 × Sleep Quality 
      - 0.011 × Stress Level - 0.049 × Sleep Hours + 0.25 × Academic Satisfaction
```

The result is clamped to a valid GPA range of 3.0 to 5.0.

## 💻 Usage

1. **Open the Application**: Simply open `index.html` in a web browser
2. **Read the Warning**: Review the research limitations modal (appears on every visit)
3. **Enter Your Data**: Fill in the required fields:
   - Daily Study Hours
   - Daily Screen Time
   - Sleep Quality (1-5)
   - Stress Level (1-5)
   - Sleep Hours
   - Academic Satisfaction (optional)
4. **Calculate**: Click the "Calculate GPA" button
5. **View Results**: Your predicted GPA and performance description will appear in the result panel

### Example Input
- Study Hours: 4 hours
- Screen Time: 6 hours
- Sleep Quality: 4 (Good)
- Stress Level: 3 (Moderate)
- Sleep Hours: 7 hours
- Academic Satisfaction: 4 (High)

**Result**: Predicted GPA with personalized feedback

## 🛠 Technology Stack

- **HTML5**: Semantic markup and structure
- **CSS3**: 
  - CSS Variables for theming
  - Flexbox and Grid layouts
  - Responsive media queries
  - Animations and transitions
- **JavaScript (Vanilla)**:
  - DOM manipulation
  - Form validation
  - Theme management
  - Local storage for preferences
- **No Dependencies**: Pure vanilla JavaScript, no frameworks or libraries required

## 📁 Project Structure

```
Web-app/
│
├── index.html              # Main application file
├── icon.png                # Application favicon
├── README.md              # This file
└── The Effect of Sleep Duration on University Students Academic Performance.pdf
    └── Research paper      # Source research document
```

## 📱 Responsive Design

The application is fully responsive with breakpoints optimized for:

- **Large Desktops** (1400px+): Optimal spacing and layout
- **Desktops** (1200px): Adjusted container and gaps
- **Tablets** (1024px): Single-column layout
- **Small Tablets** (768px): 2-column input grid
- **Large Phones** (480px): Single-column inputs
- **Small Phones** (360px): Compact layout
- **Landscape Mode**: Optimized horizontal layout

### Touch-Friendly Features
- Minimum 44px touch targets for buttons
- 16px font size on inputs (prevents iOS zoom)
- Optimized spacing for mobile interaction

## ⚠️ Limitations

This calculator has several important limitations:

1. **Limited Variables**: Only measures sleep duration, sleep quality, study hours, screen time, and stress level. Important factors like cognitive ability, self-discipline, learning strategies, teaching quality, motivation, and psychological well-being are not included.

2. **Sample Limitations**: Based on convenience sampling from 112 students, limiting generalizability.

3. **Self-Reported Data**: All data was self-reported, which may introduce reporting bias.

4. **Cross-Sectional Design**: Cannot establish causation, only correlations.

5. **Limited Variance**: GPA scores were skewed toward higher values (mean GPA = 4.23), which may limit predictive power for students with lower GPAs.

6. **Low Explanatory Power**: The regression model explains only 5.9% of GPA variance, indicating that academic performance depends on many complex factors beyond basic lifestyle habits.

**Please use this calculator as a general guide rather than a definitive predictor of your academic performance.**

## 🚀 Installation

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server or build tools required

### Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/Sleep-Academic_success.git
   cd Sleep-Academic_success/Web-app
   ```

2. **Open the application**:
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. **Access the application**:
   - Direct file: Open `index.html` directly
   - Local server: Navigate to `http://localhost:8000`

## 🎨 Customization

### Changing Themes
The application uses CSS variables for easy theming. Modify the `:root` and `[data-theme="dark"]` selectors in the `<style>` section to customize colors.

### Adjusting Formulas
Update the `calculateGPA()` function in the JavaScript section to modify the regression formulas.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Areas for Contribution
- Additional research-based formulas
- Enhanced validation
- Improved accessibility
- Performance optimizations
- Additional language support

## 📄 License

This project is open source and available for educational and research purposes. Please cite the original research paper when using this application.

## 📚 References

**Research Paper**: "The Effect of Sleep Duration on University Students' Academic Performance"  
**Author**: Otabek Boboqulov  
**Institution**: Millat Umidi University, Information Technologies Faculty  
**Date**: 04.01.2026

## 👤 Author

**Otabek Boboqulov**  
Group: IT-202  
Millat Umidi University

## 🙏 Acknowledgments

Special thanks to all the volunteers who contributed to the research data collection:
- Demirbek Razzaqov
- Shabnam Mamatqulova
- Diyorbek Xamroqulov
- Diyora Olimjonova
- Afro'za Sayitova
- Sevinch Boboqulova
- Asilbek Jo'raqulov

---

**Note**: This application is for educational and research purposes. The GPA predictions are estimates based on statistical models and should not be considered definitive indicators of academic performance.

