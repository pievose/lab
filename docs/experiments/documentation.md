
# Documentation

I'm not a programmer, but I believe that coding and digital tools should be accessible to everyone.

This page is a collection of useful resources, code snippets, tools and practical tips that I have gathered along the way. It is intended for curious makers, artists and designers who want to document their creative processes and share their knowledge.

## Learning Resources

James Willett provides clear, step-by-step instructions for building a documentation website:

- [YouTube tutorial](https://www.youtube.com/watch?v=pPEUhfTZswc)
- [James Willett's website](https://jameswillett.dev/)
- [Download the starter package](https://tinyurl.com/3n4tjmnn)

Thomas Wilde has created a clear and relaxing [video tutorial](https://www.youtube.com/watch?v=DeZjkCtttss), accompanied by a lovely musical background.

Additional resources:

- [Material for MkDocs documentation](https://squidfunk.github.io/mkdocs-material/)
- [MkDocs documentation](https://www.mkdocs.org/)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Pages documentation](https://docs.github.com/en/pages)

## Tools

This website is built on [GitHub](https://github.com/) using the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

It took me a week to refresh my knowledge and figure out how to build the website. The effort was worth it, and now I can share some practical tips.

The following instructions are intended for Windows users.

### Visual Studio Code

[Download Visual Studio Code](https://code.visualstudio.com/)

Recommended extensions:

- Git Graph
- YAML by Red Hat
- Material Icon Theme

### Additional software

- [PowerShell](https://apps.microsoft.com/detail/9mz1snwt0n5d)
- [Git](https://git-scm.com/)
- [Python](https://www.python.org/)

## Installation

### Create a project folder

Create a folder for your project and extract the files from the starter package into it.

Example local path:

```text
C:\Users\user\project
```

### Set up Python

When installing Python, select the option to add Python to PATH.

If Python is already installed but is not recognised by the terminal, check your Windows environment variables:

System Properties → Environment Variables → Path → Edit → New

### Create a virtual environment

Open your project folder in Visual Studio Code and launch the PowerShell terminal.

Navigate to your project folder:

```powershell
cd "C:\Users\user\project"
```

Check your Python installation:

```powershell
python --version
```

Locate the Python executable:

```powershell
where.exe python
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate the virtual environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Check pip:

```powershell
python -m pip --version
```

Install Material for MkDocs:

```powershell
python -m pip install mkdocs-material
```

### Preview your website

```powershell
mkdocs serve
```

Open the following address in your browser:

[http://127.0.0.1:8000](http://127.0.0.1:8000)

The website will update automatically when you save changes to your documentation files.

To stop the local server, press `Ctrl + C`.

## Publishing on GitHub

Create a GitHub repository and upload your project files.

A basic project structure looks like this:

```text
project/
├── .github/
│   └── workflows/
├── docs/
│   ├── assets/
│   ├── images/
│   ├── stylesheets/
│   └── index.md
├── mkdocs.yml
└── README.md
```

You can publish your website manually using:

```powershell
mkdocs gh-deploy
```

Alternatively, you can configure GitHub Actions to publish the website automatically whenever changes are pushed to the repository.

[Publishing your site with Material for MkDocs](https://squidfunk.github.io/mkdocs-material/publishing-your-site/)

## Markdown Examples

Markdown is a lightweight markup language that allows you to format text, display images, create tables and document code without writing complex HTML.

### Text formatting

```markdown
**Bold text**

*Italic text*

~~Strikethrough text~~

`Inline code`
```

### Code blocks

An example of Arduino code:

```cpp
int sensorPin = A0;    // Potentiometer input pin
int ledPin = 13;      // LED output pin
int sensorValue = 0;  // Sensor value
```

### Code blocks with titles

```cpp title="Arduino example"
int sensorPin = A0;
int ledPin = 13;
int sensorValue = 0;
```

### Tables

| Method | Description |
| :----- | :---------- |
| `GET` | Fetch resource |
| `PUT` | Update resource |
| `DELETE` | Delete resource |

### Checklists

- [x] Prepare materials
- [x] Build a prototype
- [ ] Test the prototype
- [ ] Document the results
- [ ] Reflect on the process

## Site Navigation

Website navigation is defined in the `mkdocs.yml` configuration file.

```yaml
nav:
  - Home: index.md
  - Experiments:
      - Experiment 001: experiments/ex001.md
      - Experiment 002: experiments/ex002.md
      - Experiment 003: experiments/ex003.md
```

Each navigation entry corresponds to a Markdown file inside the `docs` folder.

## Working with Images

Images can be stored in a dedicated `images` folder.

### Basic image

```markdown
![Image description](../images/imagename.png)
```

### Image size and alignment

```markdown
![Image description](../images/imagename.png){ width="100" align="center" }
```

### Image with a caption

```markdown
![Image description](../images/imagename.png){ width="100" }
/// caption
Image caption
///
```

### Full-size image with lazy loading

```markdown
![Image description](../images/imagename.png){ loading="lazy" }
```

Remember to include descriptive alternative text for images to improve accessibility.

## Final Notes

Documentation is not only about recording successful results. It is also about observing, questioning, making mistakes, reflecting and discovering unexpected possibilities.

A failed experiment can be just as valuable as a successful one, especially when its process is documented and shared.

Keep experimenting. Keep documenting. Stay curious.
