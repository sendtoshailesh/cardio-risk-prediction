# Contributing to Cardio Risk Prediction

Thank you for your interest in contributing! This document provides guidelines for contributing to the project.

## Ways to Contribute

### 1. Report Issues
Found a bug or have a suggestion? Please open an issue with:
- Clear description of the problem
- Steps to reproduce (if applicable)
- Expected vs. actual behavior
- Python version and environment details

### 2. Improve Documentation
- Fix typos or unclear explanations
- Add examples or tutorials
- Improve code comments
- Create educational content

### 3. Enhance the Analysis
- Explore additional feature engineering techniques
- Try alternative models
- Improve hyperparameter tuning
- Add new evaluation metrics

### 4. Make Code Improvements
- Optimize performance
- Refactor for clarity
- Add more robust error handling
- Improve visualization

## Development Process

### Prerequisites
1. Fork the repository
2. Clone your fork: `git clone https://github.com/yourusername/cardio-risk-prediction.git`
3. Create a virtual environment: `python -m venv .venv`
4. Activate it: `source .venv/bin/activate`
5. Install dependencies: `pip install -r requirements.txt`

### Making Changes

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Keep commits focused and atomic
   - Write clear commit messages
   - Add comments for complex logic

3. **Update documentation**
   - If adding features, update README.md
   - Document new assumptions in the notebook
   - Update relevant markdown files

4. **Test your changes**
   - Run the notebook with your changes
   - Verify all cells execute successfully
   - Check for any new warnings or errors

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Submit a Pull Request**
   - Describe what changes you made and why
   - Reference any related issues
   - Include before/after results if applicable

## Coding Standards

### Python Style
- Follow PEP 8 guidelines
- Use meaningful variable names
- Add docstrings for functions
- Keep lines under 100 characters (where practical)

### Jupyter Notebooks
- Organize into logical sections with markdown headers
- Include explanatory text between code cells
- Avoid duplicate cells (merge if necessary)
- Clear cell outputs before committing (optional, but preferred)

### Documentation
- Use clear, concise language
- Explain the "why" not just the "what"
- Include relevant citations or sources
- Add examples where helpful

## Healthcare Considerations

When contributing to healthcare-related changes:
- Consult relevant medical literature
- Ensure proposed changes don't introduce bias
- Document clinical assumptions explicitly
- Consider regulatory compliance (HIPAA, etc.)
- Validate changes on diverse patient populations

## Testing

For any model-related changes:
1. Run baseline model to establish performance
2. Apply your changes
3. Compare metrics (accuracy, recall, AUC-ROC)
4. Report performance impact
5. Verify overfitting gap (<2%)

Example:
```
Before: Accuracy 72.30%, Recall 71.83%, Gap 1.36%
After: Accuracy 72.45%, Recall 71.95%, Gap 1.40%
Improvement: +0.15% accuracy, +0.12% recall
```

## Pull Request Checklist

Before submitting:
- [ ] Code follows style guidelines
- [ ] Documentation is updated
- [ ] Notebook runs without errors
- [ ] New features are tested
- [ ] Commit messages are clear
- [ ] Changes are focused (one feature per PR)
- [ ] Referenced issues or related work

## Community Guidelines

We're committed to a welcoming and inclusive community:
- Be respectful and professional
- Assume good intent
- Focus on the idea, not the person
- Provide constructive feedback
- Help others learn and improve

## Questions?

- Open an issue for questions
- Check existing discussions
- Review documentation before asking
- Be specific about what you need help with

## Recognition

Contributors will be recognized in:
- README.md (for significant contributions)
- Release notes (for new features)
- GitHub contributors page (automatic)

Thank you for making this project better! 🙏

---

**Happy Contributing!** 🚀
