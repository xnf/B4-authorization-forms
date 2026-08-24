# Bootstrap 5 Authorization Forms

Vertically centred authorization-form examples built with **Bootstrap 5.3**. The repository includes login, sign-up, password-reset, and two-factor-authentication layouts.

| File | Purpose |
| --- | --- |
| `login.html` | Login form with error-state examples. |
| `signup.html` | Sign-up form with valid and invalid field examples. |
| `reset.html` | Password-reset form with error-state feedback. |
| `2fa.html` | Two-factor-authentication form with verification and resend actions. |

The pages use one small custom stylesheet for vertical alignment. The layouts otherwise rely on Bootstrap utilities and components, so they can be copied into an existing project and connected to its own form handling.

## Bootstrap 5 migration notes

The forms now load Bootstrap 5.3 from its official CDN. Bootstrap 4 alpha-era classes were replaced with their Bootstrap 5 equivalents: `card-block` is now `card-body`, `form-group` spacing is expressed with `mb-3`, `text-right` is now `text-end` or `text-sm-end`, and `btn-block` is replaced by `w-100`. Validation examples use Bootstrap 5's `is-valid`, `is-invalid`, `valid-feedback`, and `invalid-feedback` classes.

External links opened in new tabs include `rel="noopener noreferrer"`, and form feedback is associated with inputs through `aria-describedby` where relevant.

## Resources

- [Bootstrap 5 documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- [Font Awesome 4 icons](https://fontawesome.com/v4/icons/)
