
# Generating images to describe concepts

Useful to include in slides and/or videos when making presentations.

```python
def images_about_concept(
    concept, 
    expert="illustrator", 
    n_words_to_explain_concept=0, 
    get_text=get_chatgpt_response,  # TODO: get_text? Perhaps something more precise?
    get_image=get_dalle_response
):
    chatgpt_prompt = f"As a {expert}, describe an image that would illustrate the concept of {concept}."
    if n_words_to_explain_concept:
        concept_prompt = f"Explain what {concept} is in around {n_words_to_explain_concept} words."
        concept_description = get_text(concept_prompt)
        chatgpt_prompt = f"\nHere's an explanation of what {concept is}: {concept_description}"
    image_description = get_text(concept_prompt)
    return get_image(image_description)
```



