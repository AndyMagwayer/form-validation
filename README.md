# Form Validation
![Screen](https://github.com/AndyMagwayer/form-validation/blob/main/Form-Validation-01.png)

This is a simple form validation project built with HTML, CSS, and JavaScript. It provides basic client-side validation for input fields in a form.
 ## Deploy:
https://orm-validation-magamed.netlify.app/
## Installation

1. Clone the repository:

   bash
   git clone https://github.com/AndyMagwayer/form-validation.git
   
2. Open `index.html` in your web browser.

## Usage

Once the project is installed and running in your browser, you can use the form to input data. The form will validate the input fields and display error messages if the input does not meet the specified requirements.

## Contributing

Contributions are welcome! If you find any issues or have suggestions for improvement, please open an issue or submit a pull request.

### Guidelines for Contributing

- Fork the repository
- Create a new branch: `git checkout -b feature/your-feature-name`
- Make your changes
- Commit your changes: `git commit -m 'Add amazing feature'`
- Push the branch: `git push origin feature/your-feature-name`
- Submit a pull request

## License

This project is licensed under the [MIT License](LICENSE).

## An invalid-looking field does not block submit

The three inputs in [index.html](index.html) are plain text, and [script.js](script.js) applies classes on input but does not cancel form submission. When adapting this as a real form, add validation to the submit path and test submitting with sample invalid values; the red border alone is feedback, not a gate.
