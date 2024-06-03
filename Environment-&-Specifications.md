## **Development Environment**
- **Programming languages, frameworks, and libraries**: TypeScript, Next.js, iron-session, mqtt, Python
- **Development tools**: VSCode, Zed, Postman
- **Coding standards**:
  - `camelCase` for variables and functions
  - `PascalCase` for components
  - `kebab-case` for files
  - 2 spaces indentation
- **APIs**: Sensatives API Yggio
- **Databases**: None
- **Servers**: Next.js
- **Services**:
  - Vercel for cloud hosting

### Python
Python is used for generating the ESG report.
- In the Docker image, Python is bundled and invoked directly from Next.js.
- On Vercel, the Python code is deployed as a [serverless function](https://vercel.com/docs/functions/runtimes/python)
  and invoked over HTTP.
- In development, create a virtual environment and activate it so that the app finds the right dependencies:
  ```
  $ python3 -m venv my-python-env
  $ my-python-env/bin/pip install -r requirements.txt
  $ source my-python-env/bin/activate
  $ npm run dev
  ```