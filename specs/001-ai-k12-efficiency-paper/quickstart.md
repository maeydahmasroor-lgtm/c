# Quickstart Guide

This guide explains how to build and run the Docusaurus book locally.

## Prerequisites

-   [Node.js](https://nodejs.org/en/) (v20 or later)
-   [Yarn](https://yarnpkg.com/) or [npm](https://www.npmjs.com/)

## Installation

1.  Navigate to the `docs` directory:
    ```bash
    cd docs
    ```
2.  Install the dependencies:
    ```bash
    npm install
    ```
    or
    ```bash
    yarn install
    ```

## Running the Development Server

1.  From the `docs` directory, run the following command:
    ```bash
    npm run start
    ```
    or
    ```bash
    yarn start
    ```
2.  This will start a local development server and open up a browser window. Most changes are reflected live without having to restart the server.

## Building the Static Site

1.  From the `docs` directory, run the following command:
    ```bash
    npm run build
    ```
    or
    ```bash
    yarn build
    ```
2.  This command generates static content into the `build` directory and can be served using any static contents hosting service.
