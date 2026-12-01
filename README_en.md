# LogScope | Log Analyzer

[Español](README_es.md) | **English**

IT log analysis plugin for ChatGPT. LogScope interprets logs from systems, servers, networks, and applications: it identifies errors and warnings, summarizes frequencies, rebuilds timelines, and detects patterns across multiple files.

It keeps **evidence**, **interpretation**, and **hypotheses** clearly separated, assigns **severity** and **confidence** levels to its conclusions, and suggests **safe diagnostic steps** for IT support teams.

## Features

- Error and warning detection
- Frequency summaries of recurring events
- Timeline reconstruction
- Pattern detection and correlation across multiple files
- Separation of evidence, interpretation, and hypotheses
- Severity (critical, high, medium, low, informational) and confidence (high, medium, low) ratings
- Safe, non-destructive diagnostic recommendations
- Three response modes: quick analysis, detailed analysis, and targeted investigation

## Plugin info

| Field | Value |
|---|---|
| Name | LogScope \| Analizador de Logs |
| Version | 0.1.0 |
| Category | Developer Tools |
| Capabilities | File analysis, Technical support |
| Author | Camilo Mesa |
| License | MIT |

## Installation

1. Download `logscope-plugin.zip` from this repository (or from the **Releases** section, if available).
2. Open ChatGPT and go to the plugins section of your account.
3. Install the plugin from the ZIP file using the option available in your account.

> **Note:** Plugins are a recent feature and menu names may vary between accounts and versions. If you cannot find an option to install from a ZIP file, check whether your plan or workspace supports custom plugins.

## Usage

Open a chat, select **LogScope**, attach one or more log files, and use one of the example prompts.

For better results, provide:

- The source system, service, or application
- The problem you are investigating, if there is a specific one
- The approximate date and time of the incident
- The type of analysis you need (quick, detailed, or targeted investigation)

### Example prompts

The plugin is configured in Spanish by default. English equivalents are shown for reference.

1. `Analiza estos registros e identifica los errores más importantes.`
   (Analyze these logs and identify the most important errors.)
2. `Busca patrones y eventos recurrentes en estos registros.`
   (Look for patterns and recurring events in these logs.)
3. `Investiga este código de error y recomienda pasos de diagnóstico.`
   (Investigate this error code and recommend diagnostic steps.)

## Example logs

The [`examples/`](examples/) folder contains fictitious test files with no real or sensitive data, along with expected results to verify the tool's behavior:

- `apache_access.log` and `apache_error.log`: HTTP errors on an Apache server
- `auth.log`: failed authentication attempts on a Linux server

## Expected output

A typical LogScope report includes:

1. **Summary** of the analyzed files and time range
2. **Key findings** with severity and confidence
3. **Evidence** (exact log lines or counts)
4. **Interpretation** of what the evidence suggests
5. **Hypotheses** about possible root causes
6. **Recommended diagnostic steps**, safe and non-destructive

## Privacy

Do not upload logs containing passwords, tokens, private keys, personal data, or confidential information. Anonymize logs before analysis whenever possible.

## Limitations

- Results are AI-generated and should be verified before acting on them.
- Hypotheses are not confirmed root causes.
- LogScope does not access systems or infrastructure: it only works with the files you provide.
- Very large log files may need to be split or filtered first.
- Any change to infrastructure requires human validation and authorization.

## Version history

- **0.1.0**: Initial release.

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Camilo Mesa
