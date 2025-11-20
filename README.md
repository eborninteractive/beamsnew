# 📘 Beams Case API
Public REST endpoint for retrieving *case* posts from the Beams WordPress installation.

---

## 📑 Table of Contents
- [📘 Beams Case API](#-beams-case-api)
- [🔗 Endpoint](#-endpoint)
- [📥 Query Parameters](#-query-parameters)
- [📤 Example Request](#-example-request)
- [📦 Example Response (shortened)](#-example-response-shortened)
- [🧩 Field Description](#-field-description)
  - [Main Fields](#main-fields)
  - [ACF Fields](#acf-fields-custom-fields)
- [📚 Pagination](#-pagination)
- [⚠️ Error Codes](#-error-codes)
- [📄 License](#-license)

---

## 🔗 Endpoint
```
GET https://beams.se/wp-json/wp/v2/case
```
Returns a list of case objects (custom post type: `case`).

---

## 📥 Query Parameters

| Parameter | Type | Description | Example |
|----------|------|-------------|---------|
| page | integer | Page number (pagination) | 2 |
| per_page | integer | Number of items per page | 10 |
| orderby | string | Order field (e.g. `date`, `title`) | date |
| order | string | Sort direction | desc |
| slug | string | Filter by slug | my-case |
| status | string | Post status | publish |

---

## 📤 Example Request
```bash
curl "https://beams.se/wp-json/wp/v2/case?per_page=5&orderby=date&order=desc"
```

---

## 📦 Example Response (shortened)
<details>
<summary>Click to expand response</summary>

```json
{
  "id": 8331,
  "date": "2025-10-27T16:04:40",
  "slug": "x-ray-experiment-for-more-accurate-cancer-tests",
  "status": "publish",
  "type": "case",
  "link": "https://beams.se/case/x-ray-experiment-for-more-accurate-cancer-tests/",
  "title": { "rendered": "X-ray experiment for more accurate cancer tests" },
  "content": { "rendered": "<p>Early detection of …</p>" },
  "acf": {
    "hide_case": false,
    "short_description": "",
    "start_date": "20211101",
    "end_date": "20230930"
  }
}
```
</details>

---

## 🧩 Field Description

### Main Fields
| Field | Type | Description |
|--------|--------|-------------|
| id | integer | Unique identifier |
| date | string | Publication date |
| modified | string | Last modified date |
| slug | string | URL-friendly slug |
| status | string | Publication status |
| type | string | Post type (always `case`) |
| title.rendered | string | Title (HTML) |
| content.rendered | string | Content (HTML) |
| link | string | Public URL |
| acf | object | All ACF fields associated with the case |

---

### ACF Fields (custom fields)
<details>
<summary>Click to expand list of ACF fields</summary>

- `hide_case` – boolean  
- `turn_off_highlights` – boolean  
- `dictionary_terms` – string  
- `short_description` – string  
- `start_date`, `end_date` – date in `YYYYMMDD` format  
- `topimage` – image object (ID, URL, width, height)  
- `cards` – array of content cards  
- `sourcefiles` – array of files  
- `company_logos` – array of logos  
</details>

---

## 📚 Pagination
The API returns the following headers:

- `X-WP-Total` – total number of posts  
- `X-WP-TotalPages` – total number of pages  

---

## ⚠️ Error Codes

| Code | Meaning |
|------|---------|
| 200 OK | Successful request |
| 400 Bad Request | Invalid parameters |
| 404 Not Found | Resource not found |
| 500 Internal Server Error | Server error |

---

## 📄 License
This documentation may be freely used within the project.
