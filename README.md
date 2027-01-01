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

## Choose mobile input hints independently of the visual validator

All three controls in [index.html](index.html) use `type="text"`, so the names of the number and email fields do not request specialized virtual keyboards. For a phone-format exercise, use `inputmode="tel"` without losing the punctuation in the value; use `inputmode="email"` for the email field. Test those keyboard hints on a phone separately from [script.js](script.js) validation, using fictional values.
