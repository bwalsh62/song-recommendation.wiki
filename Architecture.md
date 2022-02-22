# Overview

1. User listens to song
2. Metadata logged
3. Retrain model
4.

## Pipeline Details

### User Listens

User listens to a song powered by [Wowza Streaming Engine on AWS](https://aws.amazon.com/marketplace/solutions/media-entertainment/video-audio-streaming/)

### Metadata Logged

When the user stops listening, either through the app closing, switching songs, or playing the entire song, metadata about the listen is [logged in a DynamoDB (NoSQL) database](https://aws.amazon.com/getting-started/hands-on/design-a-database-for-a-mobile-app-with-dynamodb/)

### ML Model Retrain

The Machine Learning (ML) Model will be retrained and deployed through [Amazon SageMaker](https://aws.amazon.com/sagemaker/mlops/)

## Database Structure

```
Notional relational tables... reconsider with NoSQL and DynamoDB
User
id | first | last | date_joined

Listen
id | user_id | song_id | song_source_id
```