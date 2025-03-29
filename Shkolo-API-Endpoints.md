# 📌 Shkolo API Endpoints

| Endpoint | Method | Description | Parameters | Response Format | Status Codes |
|----------|--------|-------------|------------|-----------------|--------------|
| `/ajax/diary/getGradesForPupil` | `GET` | Fetches all grades for a pupil | `pupil_id`, `_` | HTML | `200`, `401` |
| `/ajax/diary/getScheduleForClass` | `GET` | Gets weekly schedule for a pupil | `pupil_id`, `year`, `week`, `class_year_id`, `_` | HTML | `200`, `401` |
| `/ajax/diary/getAbsencesForPupil` | `GET` | Retrieves absences for a pupil | `pupil_id`, `_` | HTML | `200`, `401` |
| `/ajax/diary/getFeedbacksForPupil` | `GET` | Fetches teacher feedback for a pupil | `pupil_id`, `_` | HTML | `200`, `401` |
| `/ajax/diary/getHomeworks` | `GET` | Gets assigned homework for a pupil | `pupil_id`, `_` | HTML | `200`, `401` |
| `/ajax/diary/getControlTests` | `GET` | Retrieves control tests with filters | `pupil_id`, `fromDate`, `toDate`, `previousMonth`, `currentMonth`, `currentWeek`, `currentDay`, `includeDeleted`, `filterOnCourse`, `_` | HTML | `200`, `401` |

## 🔒 **Authentication**
- These endpoints **require session authentication** and return **HTML instead of JSON**.
- **Send session cookies** from a logged-in browser.
- Unauthorized requests may return **401 Unauthorized** or redirect to the **login page**.