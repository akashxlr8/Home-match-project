# HomeMatch Application
## AI-Powered Personalized Real Estate Search

### Overview
HomeMatch is an innovative application that leverages Large Language Models (LLMs) and vector databases to transform standard real estate listings into personalized narratives that resonate with potential buyers' unique preferences and needs.

### Features
- **Synthetic Data Generation**: Creates diverse real estate listings using GPT-4o-mini
- **Vector Database Storage**: Stores listings with semantic embeddings in ChromaDB
- **Natural Language Processing**: Parses buyer preferences in natural language
- **Semantic Search**: Finds properties matching buyer preferences using vector similarity
- **Personalized Descriptions**: Generates tailored listing descriptions for each buyer

### Technical Architecture
1. **Data Layer**: ChromaDB vector database with OpenAI embeddings
2. **Processing Layer**: LLM-based preference parsing and description generation
3. **Search Layer**: Semantic similarity search using vector embeddings
4. **Application Layer**: End-to-end workflow orchestration

### Requirements
- Python 3.8+
- OpenAI API key (Vocareum)
- Required packages: openai, chromadb, langchain-openai, pandas, numpy

### Installation
1. Install dependencies:
   ```
   pip install openai chromadb langchain-openai pandas numpy
   ```

2. Set up environment variables:
   ```
   VOCAREUM_API_KEY=your_api_key_here
   ```

### Usage
1. **Initialize the application**:
   ```python
   home_match_app = HomeMatchApplication()
   home_match_app.initialize()
   ```

2. **Run a complete workflow**:
   ```python
   results = home_match_app.run_complete_workflow("family_suburban", top_k=3)
   ```

### Buyer Scenarios
- **family_suburban**: Family looking for suburban home with good schools
- **young_professional**: Professional seeking modern urban living
- **retiree_downsizing**: Retiree looking for accessible, low-maintenance home
- **luxury_buyer**: High-end buyer seeking exclusive luxury property
- **first_time_buyer**: First-time buyer looking for affordable starter home

### File Structure
- `HomeMatch.ipynb` - Main application notebook
- `listings.txt` - Generated real estate listings
- `HomeMatchReadme.txt` - This documentation file
- `./chroma_db/` - Vector database storage (created automatically)

### API Usage
The application uses OpenAI's API through Vocareum routing:
- Base URL: https://openai.vocareum.com/v1
- Models: GPT-4o-mini for text generation, text-embedding-ada-002 for embeddings

### Performance
- Generates 10+ diverse listings in ~30 seconds
- Processes buyer preferences in ~5 seconds
- Semantic search completes in ~2 seconds
- Full workflow typically completes in 30-60 seconds

### Troubleshooting
1. **API Key Error**: Ensure your Vocareum API key starts with "voc"
2. **Vector Database Error**: Run Phase 3 to initialize the database
3. **Import Errors**: Install all required packages
4. **Performance Issues**: Reduce top_k parameter for faster results

### Support
For issues or questions about the HomeMatch application, please refer to the code comments and documentation within the Jupyter notebook.

### License
This project is created for educational purposes as part of the Udacity AI Programming course.
