
PROGRAM ClinicTriageSystem

// ---------- CONSTANTS ----------
CONSTANT EMERGENCY_SCORE = 8
CONSTANT URGENT_SCORE = 4
CONSTANT HIGH_FEVER = 39.0

// ---------- VARIABLES AND DATA TYPES ----------
// name: String            age: Integer
// temperature: Real       hasBleeding: Boolean
// hasBreathingProblem: Boolean
// score: Integer          level: String
// queue: List of patients (sorted by score, highest first)

// ---------- MODULE 1: REGISTRATION ----------
FUNCTION registerPatient(queue)
    INPUT name, age, temperature
    INPUT hasBleeding, hasBreathingProblem   // TRUE or FALSE
    IF age < 0 OR age > 120 OR temperature < 30 OR temperature > 45 THEN
        DISPLAY "Invalid data. Try again."
        RETURN
    END IF
    score = calculateUrgency(age, temperature, hasBleeding, hasBreathingProblem)
    level = getLevel(score)
    addToQueue(queue, name, age, score, level)
    DISPLAY name, "registered as", level
END FUNCTION

// ---------- MODULE 2: URGENCY SCORING ----------
FUNCTION calculateUrgency(age, temperature, hasBleeding, hasBreathingProblem)
    score = 0
    isHighFever = (temperature >= HIGH_FEVER)       // Boolean logic
    isVulnerable = (age < 5 OR age > 65)            // Boolean logic
    IF isHighFever THEN score = score + 3
    IF hasBleeding THEN score = score + 4
    IF hasBreathingProblem THEN score = score + 5
    IF isVulnerable THEN score = score + 2
    RETURN score
END FUNCTION

FUNCTION getLevel(score)
    IF score >= EMERGENCY_SCORE THEN
        RETURN "Emergency"
    ELSE IF score >= URGENT_SCORE THEN
        RETURN "Urgent"
    ELSE
        RETURN "Normal"
    END IF
END FUNCTION

// ---------- MODULE 3: QUEUE MANAGEMENT ----------
FUNCTION addToQueue(queue, name, age, score, level)
    position = 1
    WHILE position <= LENGTH(queue) AND queue[position].score >= score
        position = position + 1
    END WHILE
    INSERT patient(name, age, score, level) INTO queue AT position
END FUNCTION

FUNCTION callNextPatient(queue)
    IF queue is empty THEN
        DISPLAY "No patients waiting."
    ELSE
        next = REMOVE first patient FROM queue
        DISPLAY "Now calling:", next.name, "-", next.level
    END IF
END FUNCTION

// ---------- MODULE 4: DISPLAY ----------
FUNCTION displayQueue(queue)
    IF queue is empty THEN
        DISPLAY "Queue is empty."
    ELSE
        FOR EACH patient IN queue
            DISPLAY patient.name, patient.level, patient.score
        END FOR
    END IF
END FUNCTION

// ---------- MAIN PROGRAM ----------
MAIN
    queue = empty list
    running = TRUE
    WHILE running = TRUE
        DISPLAY "1.Register 2.Call Next 3.View Queue 4.Exit"
        INPUT choice
        IF choice = 1 THEN registerPatient(queue)
        ELSE IF choice = 2 THEN callNextPatient(queue)
        ELSE IF choice = 3 THEN displayQueue(queue)
        ELSE IF choice = 4 THEN running = FALSE
        ELSE DISPLAY "Invalid choice."
        END IF
    END WHILE
    DISPLAY "System closed."
END MAIN
