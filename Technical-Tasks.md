# Flutter App Showcase

This repository contains a minimal example of a Flutter app built using the Model-View-Presenter (MVP) and Clean Architecture principles. The app is divided into two main features: `app_init` and `auth`.

## Features

- `app_init`: This feature is used to display a splash screen and initialize the app's state.
- `auth`: This feature contains auth-related screens, such as login.

## Login Page

The `auth` feature includes a `login_page` that is currently not being shown anywhere. It is a vanilla page/model/presenter structure without any implementation. Your task is described in the section below.

**Note:** Make sure to install `fvm` and run `fvm install` to use the proper Flutter version for this project. After completing the task, run the `make check` command and commit any formatting or test image changes it adds.

## Tasks

1. Familiarize yourself with the `README.md` file and the architecture description briefly.
2. Inside `AppInitPresenter`, open the login page using `AppInitNavigator` after `appInitUseCase` finishes successfully.
3. Enable the login button when both fields are filled. Use `LoginViewModel` and `LoginPresentationModel` to hold a `bool` `isLoginEnabled` and reference this in the view.
4. Implement the presentation model to disable the login button if no text is provided in either the username or password field.
5. Call the login use case to perform the login operation upon clicking the login button. `LoginUseCase` is already created for you; you just need to inject it into the presenter and use it. See `AppInitPresenter` for reference.
6. While the login use case is working, show `CircularProgressIndicator` in place of the login button. (See `AppInitPage` for reference.)
7. If the user logs in successfully, show a success dialog using `AlertDialogRoute`.
8. If login fails, show an error dialog using `ErrorDialogRoute`.

### Getting Started

To complete the task, please fork this repo to your own space and work on a separate feature branch. When done, issue a pull request to your own repo and send the link to the pull request in your own repo. **Note:** Do not open a pull request to the upstream repository (`MeYo0o/troylab-technical-task`).