---
name: sjtu-canvas-skill
description: Interacts with the SJTU Canvas API to manage courses, assignments, and files. Use this skill for tasks related to SJTU Canvas.
---

# SJTU Canvas Skill

This skill provides a command-line interface (CLI) to interact with the Shanghai Jiao Tong University (SJTU) Canvas Learning Management System. It allows you to access course information, manage assignments, and handle files.

## 1. Configuration

Configuration is handled via CLI options or environment variables. You can also create a `.env` file in the project root to store your credentials.

### Environment Variables

- `TOKEN`: Your Canvas API token.
- `BASE_URL`: The base URL for the Canvas instance (defaults to `https://oc.sjtu.edu.cn`).

### CLI Options

- `--token`: Your Canvas API token.
- `--base-url`: The base URL for the Canvas instance.
- `--json`: Output raw JSON instead of formatted tables (ideal for agent usage).

### How to get an API Token

1.  Log in to your SJTU Canvas account.
2.  Go to **Account** > **Settings**.
3.  Scroll down to the **Approved Integrations** section.
4.  Click **+ New Access Token**.
5.  Give it a purpose (e.g., "Gemini CLI Agent") and an expiration date.
6.  Click **Generate Token**.
7.  **Important**: Copy the generated token immediately. You will not be able to see it again.

## 2. Commands

All commands are available via the `main` entry point. You can run them using `uv run main [command]`.

---

### **`list-courses`**

Lists all active courses for the current user.

**Command:**

```bash
uv run main list-courses
```

---

### **`list-assignments <course_id>`**

Lists all assignments for a given course.

**Parameters:**

- `course_id`: The ID of the course.

**Command:**

```bash
uv run main list-assignments <course_id>
```

---

### **`submit <course_id> <assignment_id> <files...>`**

Submits one or more files for an assignment.

**Parameters:**

- `course_id`: The ID of the course.
- `assignment_id`: The ID of the assignment.
- `files`: One or more paths to the files to submit.

**Options:**

- `--comment <comment>`: Add a text comment to the submission.

**Command:**

```bash
uv run main submit <course_id> <assignment_id> <file1> <file2> --comment "My submission"
```

---

### **`get-me`**

Gets the profile of the current user.

**Command:**

```bash
uv run main get-me
```

---

### **`list-files <course_id>`**

Lists all files for a given course.

**Parameters:**

- `course_id`: The ID of the course.

**Command:**

```bash
uv run main list-files <course_id>
```

---

### **`list-folders <course_id>`**

Lists all folders for a given course.

**Parameters:**

- `course_id`: The ID of the course.

**Command:**

```bash
uv run main list-folders <course_id>
```

---

### **`download-file <url>`**

Downloads a file from a specific URL.

**Parameters:**

- `url`: The URL of the file to download.

**Options:**

- `--path <path>`: The directory to save the file in (defaults to the current directory).

**Command:**

```bash
uv run main download-file <file_url> --path /path/to/save
```

---

## 3. Complex Workflows (Recommended for Agents)

When users provide a **Chinese course name** instead of a numeric `course_id`, always resolve the course ID first, then run downstream commands.

### Workflow A: Chinese Course Name -> Course ID -> Course Queries

1. List courses in JSON mode:

```bash
uv run main --json list-courses
```

2. Find the target course by name (exact match or contains match), then extract its `id`.

3. Use that `course_id` for follow-up operations, for example:

```bash
uv run main list-assignments <course_id>
uv run main list-folders <course_id>
uv run main list-files <course_id>
```

Important:

- Never guess `course_id` from the course name.
- If multiple courses match the same Chinese name, ask the user to confirm by showing candidate IDs and term names.

### Workflow B: Course ID -> List Files -> Download URL -> Download File

For file downloads, do not call `download-file` directly unless you already have a valid file URL.

1. Resolve `course_id` first (use Workflow A if needed).

2. List files for that course:

```bash
uv run main --json list-files <course_id>
```

3. From the returned file list, select the target file and read its `url` field.

4. Download using the URL:

```bash
uv run main download-file "<file_url>" --path ./downloads
```

Important:

- The download URL is usually time-limited; fetch and use it promptly.
- If download fails due to expired signature, re-run `list-files` to obtain a fresh URL and retry.
