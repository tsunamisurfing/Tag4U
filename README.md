# Tag4U — AI-Powered Social Recommendation App

Tag4U is a social application that delivers personalized recommendations based on user data and social-graph signals. It combines a Flutter mobile interface with a Supabase-backed data layer and OpenAI API integration to generate AI-powered recommendation features.

## Features

- Personalized recommendations tailored to each user
- Social graph functionality connecting users and their interests
- AI-powered application features powered by the OpenAI API
- Flutter mobile interface for browsing and interacting with personalized content

## How It Works

1. The Flutter app collects and displays user and social-graph data stored in the database.
2. Backend workflows send relevant user context to the OpenAI API through REST calls.
3. AI-generated outputs are combined with recommendation logic to produce personalized results.
4. Recommendations are returned to the app and presented in the mobile interface.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Mobile app | Flutter (Dart) |
| AI integration | OpenAI API (REST) |
| Backend / database | Supabase |
| Recommendation | Custom recommendation logic over user data and social-graph signals |

## My Contribution

I built the application end to end, including:

- Integrating the OpenAI API into the backend to support AI-powered features
- Implementing backend workflows connecting user data, AI-generated outputs, and recommendation logic
- Developing the Flutter mobile interface for user interaction and personalized content delivery
- Designing the personalized recommendation and social-graph functionality

## Getting Started

### Prerequisites

- Flutter SDK
- A Supabase project
- An OpenAI API key

### Setup

```bash
git clone https://github.com/tsunamisurfing/Tag4U.git
cd Tag4U
flutter pub get
```

Configure your environment variables before running the app. Never commit real credentials to the repository.

```bash
# Example only — adjust names to match your local configuration
OPENAI_API_KEY=your_openai_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

Run the app:

```bash
flutter run
```

## Testing

Testing was done hands-on throughout development:

- Early builds were tested in the Xcode iOS simulator.
- Later builds were deployed directly to a physical phone to verify the full flow end to end, including the recommendation experience with real user tags.

## Known Limitations

- **Recommendation quality vs. model cost:** Lower-cost AI models produced recommendations that were too broad. Fine-grained recommendations depended on a large amount of tag information continuously built up by users; with only a few tags, recommendations were not specific enough. Using higher-cost models improved quality but raised API cost significantly, so there is a real trade-off between recommendation precision and operating cost.
- **Cold start and community growth:** The recommendation quality depends on users continuously contributing tags, which makes the product hard to bootstrap — a new community has too little tag data for precise recommendations, and growing that community is itself a challenge.

## Future Improvements

- Improve recommendation quality for new users with limited data (cold-start problem)
- Add automated tests for the recommendation and API-integration logic
- Cache AI-generated results to reduce latency and API cost
