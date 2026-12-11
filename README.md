# Form Validation
![Screen](https://github.com/AndyMagwayer/form-validation/blob/main/Form-Validation-01.png)

This is a simple form validation project built with HTML, CSS, and JavaScript. It provides basic client-side validation for input fields in a form.
 ## Deploy:
https://orm-validation-magamed.netlify.app/

## Quick manual checks

Use fictional values. [`index.html`](index.html) pairs each of the name, number and email inputs with an `.indicator` element. [`main.css`](main.css) styles the validation state on the surrounding `.input-box`.

| Check | What to look for |
| --- | --- |
| Compare an empty email with a malformed sample | Observe the indicator as the field changes. |
| Enter text in the number field | Check whether its feedback updates independently of email. |
| Correct an invalid field | Confirm the old feedback is replaced, not left on screen. |

This is a client-side demo; visible feedback is not evidence that data was submitted or validated by a server.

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
