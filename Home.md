Welcome to the tryGit wiki!

```mermaid


stateDiagram-v2

%% states  
INACTIVE: INACTIVE
START: START
STOP: STOP
ACTIVATING: ACITVATING
ACTIVE: on_enter_active()\nACTIVE\nmachine_activated()
RECOGNIZING_FACE: RECOGNIZING_FACE\nrecognize_face()
RECOGNITION_SUCCESS: on_enter_recognition_success()\nRECOGNITION_SUCCESS
RECOGNITION_FAILURE: on_enter_recognition_failure()\nRECOGNITION_FAILURE
CHECKING_DISTANCE: CHECKING_DISTANCE\ncheck_distance()
CHECKING_TEMP : CHECKING_TEMP\ncheck_temperature()
DISTANCE_RESULT_POSITIVE : on_enter_distance_result_positive()\nDISTANCE_RESULT_POSITIVE
DISTANCE_RESULT_NEGATIVE : on_enter_distance_result_negative()\nDISTANCE_RESULT_NEGATIVE
TEMP_RESULT_POSITIVE: on_enter_temp_result_positive()\nTEMP_RESULT_POSITIVE
TEMP_RESULT_NEGATIVE: on_senter_temp_result_negative()\nTEMP_RESULT_NEGATIVE
COMPLETED: on_enter_completed()\nCOMPLETED


%% transitions
INACTIVE --> ACTIVE : activate_machine()
[*] --> INACTIVE 
INACTIVE --> [*] : deactivate_machine()

ACTIVE --> RECOGNIZING_FACE : start_recognition()
RECOGNIZING_FACE --> RECOGNITION_SUCCESS : recognition_success()
RECOGNIZING_FACE --> RECOGNITION_FAILURE : recognition_failed()
RECOGNITION_FAILURE --> RECOGNIZING_FACE : start_recognition()

RECOGNITION_SUCCESS --> CHECKING_DISTANCE : start_distance_check()
DISTANCE_RESULT_NEGATIVE --> CHECKING_DISTANCE : start_distance_check()

CHECKING_DISTANCE --> DISTANCE_RESULT_POSITIVE : distance_result_success()

CHECKING_DISTANCE --> DISTANCE_RESULT_NEGATIVE : distance_result_failure()

DISTANCE_RESULT_POSITIVE --> CHECKING_TEMP : start_temperature_check()
CHECKING_TEMP --> TEMP_RESULT_POSITIVE : temp_result_success()
TEMP_RESULT_POSITIVE --> COMPLETED : show_scan_result()

CHECKING_TEMP --> TEMP_RESULT_NEGATIVE : temp_result_failure()
TEMP_RESULT_NEGATIVE --> COMPLETED : show_scan_result()




```
