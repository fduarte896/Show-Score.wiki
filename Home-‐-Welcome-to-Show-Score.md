🎬 What is Show Score?

Show Score is an iOS app that allows users to explore, track, and favorite movies and TV shows, powered by [The Movie Database (TMDB) API](https://www.themoviedb.org/documentation/api). It features an elegant SwiftUI interface, API integration, session-based authentication, and local storage of favorites.

⸻

🚀 Key Features
	•	🔍 Browse trending, top-rated, and upcoming movies/TV shows
	•	📋 View detailed info about each title, including poster, description, rating, and release date
	•	❤️ Mark content as favorites, which persists using TMDB sessions
	•	🔐 Authentication flow using TMDB’s token/session system with Safari redirection
	•	🧠 Built with Swift, SwiftUI, and MVVM architecture
	•	🗂 API keys are managed securely using .xcconfig files and Info.plist injection
	•	💡 Designed to follow best practices for clean, maintainable code

Tool/Framework.  Purpose
Swift.           Core language
SwiftUI.         UI framework
TMDB API.        External data source
MVVM.            App architecture pattern
.xcconfig + Info.plist. Secure API key management
Git & GitHub.    Version control and portfolio

🔒 API Keys & Security

To protect API credentials, the app uses a local .xcconfig file that is excluded from version control. If you want to run this project:
	1.	Copy Secrets.sample.xcconfig as Secrets.xcconfig
	2.	Insert your own TMDB API key in the format:
TMDB_API_KEY = your_tmdb_api_key

🛠️ How to Run the Project
	1.	Clone the repository: git clone https://github.com/your-username/show-score.git
	2.	Open Show Score.xcodeproj in Xcode.
	3.	Create a Secrets.xcconfig file using the provided template.
	4.	Build & run the project using Xcode.

⸻

🙋‍♂️ About the Author

Hi! I’m Felipe Duarte, an iOS developer passionate about clean UI, solid architecture, and intuitive user experiences.
This project is part of my iOS developer portfolio — feel free to explore the repo, test the app, or get in touch!
