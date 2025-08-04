# Facial Recognition Attendance System with Flask API

A comprehensive attendance management system that uses facial recognition technology to automate student attendance tracking. The system provides separate interfaces for faculty and students, with real-time face recognition capabilities using OpenCV and Flask web framework.

## 🚀 Features

### Student Features
- **Automated Attendance**: Mark attendance using facial recognition via webcam
- **Real-time Recognition**: Instant face detection and matching against registered students
- **Student Portal**: Dedicated interface for attendance marking
- **Notification System**: Visual confirmation when attendance is successfully recorded

### Faculty Features
- **Student Management**: Register new students with photo capture
- **Attendance Monitoring**: View real-time attendance records with timestamps
- **Student Details**: Access and manage student information
- **Plugin System**: Control when students can mark attendance
- **Comprehensive Reports**: Generate attendance sheets with date/time stamps

### System Features
- **Dual Interface**: Separate portals for faculty and students
- **Database Integration**: MySQL database for persistent storage
- **CSV Export**: Export attendance data for further analysis
- **Unknown Face Detection**: Handles unrecognized faces gracefully
- **Training System**: Train the model with new student images

## 🛠️ Technology Stack

- **Backend**: Python Flask
- **Database**: MySQL
- **Computer Vision**: OpenCV with LBPH Face Recognizer
- **Frontend**: HTML5, CSS3, JavaScript
- **Data Processing**: NumPy, Pandas
- **GUI**: Tkinter (for attendance marking interface)

## 📋 Prerequisites

- Python 3.7 or higher
- MySQL Server 5.7 or higher
- Webcam (for facial recognition)
- Windows/Linux/Mac OS

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone [repository-url]
cd facial-recognition-attendance-system
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Database Setup

#### Create MySQL Database
```sql
-- For Faculty System
CREATE DATABASE IF NOT EXISTS `pythonlogin` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `pythonlogin`;

CREATE TABLE IF NOT EXISTS `accounts` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  `email` varchar(100) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;

INSERT INTO `accounts` (`id`, `username`, `password`, `email`) VALUES 
(1, 'test', 'test', 'test@test.com');

-- For Student System
CREATE DATABASE IF NOT EXISTS `student` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `student`;

CREATE TABLE IF NOT EXISTS `accounts` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `password` varchar(255) NOT NULL,
  `email` varchar(100) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;
```

### 4. Configuration

#### Update Database Credentials
Edit `app.py` and `main.py` to update MySQL connection details:

```python
# In app.py (Faculty System)
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = 'your_mysql_password'
app.config['MYSQL_DB'] = 'pythonlogin'

# In main.py (Student System)
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = 'your_mysql_password'
app.config['MYSQL_DB'] = 'student'
```

### 5. Folder Structure Setup
Ensure the following folder structure exists:
```
facial-recognition-attendance-system/
├── app.py                 # Faculty system backend
├── main.py               # Student system backend
├── requirements.txt      # Python dependencies
├── haarcascade_frontalface_default.xml  # Face detection model
├── Trainner.yml          # Trained face recognition model
├── AttendanceFile.csv    # Attendance records
├── studentDetailss.csv   # Student details
├── TrainingImages/       # Student training images
├── ImagesUnknown/        # Unknown face captures
├── templates/            # HTML templates
├── static/               # CSS, JS, images
├── startTheSystem/       # Initial web interface
└── README.md
```

### 6. Start the System

#### Terminal 1 - Faculty System
```bash
python app.py
```

#### Terminal 2 - Student System
```bash
python main.py
```

#### Access Web Interface
Open `startTheSystem/main.html` in your web browser to access the system.

## 🎯 Usage Guide

### For Faculty

1. **Login**: Access the faculty portal using credentials (default: test/test)
2. **Register Students**: 
   - Click "New Student" to add new students
   - Capture student photos using webcam
   - Train the system with new images
3. **Manage Attendance**:
   - Use "Plugin System" to enable attendance marking
   - View attendance records in "Show Attendance"
   - Access student details anytime

### For Students

1. **Access Portal**: Navigate to student portal
2. **Mark Attendance**:
   - Click "Take Attendance" button
   - Allow webcam access when prompted
   - System will automatically recognize and mark attendance
3. **Confirmation**: Receive visual confirmation when attendance is recorded

## 📊 Data Files

### AttendanceFile.csv
Contains attendance records with:
- ID: Student ID
- NAME: Student name
- DATE: Attendance date
- TIME: Attendance time

### studentDetailss.csv
Contains student information:
- ID: Unique student identifier
- NAME: Student full name

## 🔍 Face Recognition Process

1. **Face Detection**: Uses Haar Cascade classifier to detect faces
2. **Feature Extraction**: LBPH (Local Binary Patterns Histograms) algorithm extracts facial features
3. **Model Training**: Trains on registered student images
4. **Recognition**: Matches detected faces against trained model
5. **Attendance Recording**: Updates attendance with timestamp

## 🚨 Troubleshooting

### Common Issues

1. **Camera Not Working**
   - Check if webcam is connected and enabled
   - Verify camera permissions in browser/system

2. **Database Connection Error**
   - Ensure MySQL service is running
   - Verify credentials in app.py and main.py
   - Check if databases exist

3. **Face Recognition Not Working**
   - Ensure student images are properly trained
   - Check lighting conditions during recognition
   - Verify TrainingImages folder has student photos

4. **Module Import Errors**
   - Run `pip install -r requirements.txt` again
   - Check Python version compatibility

### Debug Mode
Enable debug mode in both apps:
```python
app.debug = True
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- OpenCV community for computer vision capabilities
- Flask framework for web development
- MySQL for database management
- Contributors and testers

## 📞 Support

For support, email [your-email@example.com] or create an issue in the repository.

---

**Note**: This system is designed for educational purposes. Ensure compliance with privacy regulations when deploying in production environments.
