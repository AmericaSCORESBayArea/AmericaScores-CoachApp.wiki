
POST - /assessments

path: /coach/{coach_id}/teamseasons/{teamSeasonId}/sessions/{session_id}/assessments

payload: {
    "AssessmentResponse": "15",
    "StudentId":"12345",
    "AssessmentType":"PACER"
}


successful response: {
    "AssessmentId": "12345"
}