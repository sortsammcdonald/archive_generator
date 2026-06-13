# archive_generator

## Overview 

This repository provides a script to create a JSON archive file from writings in Markdown format. 

*Note this script is primarily made for archiving Blog entries*

## How to use
The markdown files must:
- Have a properly formated title led by the date e.g. 2026-04-08{TITLE}. This ensures that the entries are organised correctly in the JSON archive file.
- All entries must include the following frontmatter, including the dashes

---
title: 
date: 
description: {brief overview on contents}
author: 
tags:
license: {LICENSE TYPE e.g. copyright, creative commons license etc.}

---

- Markdown files should be stored in folder in the same directory as the script. 
- You will need to adjust the script to point to that folder and provide a name for the generated JSON archive folder
