← [Home](Home)


# Dataset & Methodology (Planned)

## Dataset Description
The system will utilize a combination of user-generated data and publicly available
nutritional datasets.

### Planned Data Types
- User preferences (e.g., liked/disliked foods)
- Dietary restrictions
- Nutritional information of meals (calories, protein, carbohydrates, etc.)

### Data Sources
- Public nutrition datasets
- Manually curated meal datasets
- User-provided inputs

---

## Data Preprocessing
Planned preprocessing steps include:
- Handling missing or incomplete data
- Normalizing numerical nutritional values
- Encoding categorical features
- Feature selection for model input

---

## Recommendation Methodology
The project plans to adopt a content-based or hybrid recommendation approach, focusing
on matching user preferences with meal attributes.

User preferences and dietary constraints will be compared against meal and ingredient
attributes in order to generate personalized recommendations. The selected methodology
is designed to be modular, allowing future integration of machine learning or deep
learning-based models during the CENG 408 phase.

---

## Recommendation Pipeline
This section describes the end-to-end recommendation pipeline, from raw user input to
the generation of personalized meal suggestions.

The pipeline starts with user-provided data such as dietary preferences, allergies,
and available ingredients. This information is first processed and filtered by the
backend layer. Relevant meal and nutritional data are then prepared and forwarded to
the AI recommendation module.

The AI module applies the selected recommendation logic and generates structured
personalized meal suggestions. These results are returned to the backend, formatted
appropriately, and delivered to the frontend for presentation to the user.

![Recommendation Pipeline Diagram](https://github.com/user-attachments/assets/90c80691-1739-48a2-9649-40740a7fb52d)

*Figure 3. Recommendation pipeline illustrating data preprocessing, AI-based
recommendation generation, and result delivery.*

---

## Evaluation Metrics (Planned)
The effectiveness of the recommendation system is planned to be evaluated using the
following metrics:
- Precision@K
- Recall@K
- User satisfaction metrics (optional)

At the CENG 407 stage, this section represents the planned methodology. The final
implemented approach, evaluation results, and performance analysis will be presented
during the CENG 408 phase.

