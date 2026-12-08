# Ex.No: 10  Implementation of 2D/3D game using unity
### DATE:8/12/26                                                                            
### REGISTER NUMBER : 212225230220
### AIM: 
To develop a 3D Cartoon Circuit Racing Game using Unity 3D with player-controlled car movement, AI opponent navigation, lap counting, speedometer and race timer.
### Algorithm:
```
# ALGORITHM FOR 3D CARTOON CIRCUIT RACING GAME

**Platform:** PC  
**Development Tool:** Unity 3D – Built-In Render Pipeline  
**Programming Language:** C#

## 1. Main Algorithm

1. Start the Unity application and create a new 3D project using the Built-In Render Pipeline.
2. Create the main racing scene and organize the project folders for scripts, materials, models, prefabs, audio and UI.
3. Create a ground plane and apply a green material to represent the grass area.
4. Construct a rectangular racing circuit using road sections. Apply a dark grey material to the road.
5. Create road barriers around the circuit to prevent the cars from leaving the track.
6. Add continuous white road-edge markings and dashed white centre lines to improve track visibility.
7. Create the player car using 3D objects. Add the body, cabin, wheels and headlights.
8. Attach a Rigidbody and WheelColliders to the player car to enable physics-based movement.
9. Develop the CarController script to handle acceleration, braking, reverse movement and steering using keyboard inputs.
10. Configure the steering system to provide smooth turning and stable movement at different speeds.
11. Create a camera-follow system to track the player car during the race.
12. Develop a speedometer to calculate the car's speed and display it in kilometres per hour.
13. Create an AI opponent car and attach a Rigidbody and collider.
14. Place waypoints along the centre of the racing track to define the AI car's route.
15. Develop the AIController script to move the opponent car between waypoints, rotate towards the next target and continue following the circuit.
16. Add intermediate waypoints around corners to improve the AI car's turning behaviour.
17. Create a finish-line trigger and develop a lap-counting system to detect when the player completes a lap.
18. Create a race timer to calculate and display the total race duration.
19. Design the user interface with a lap counter, speedometer, timer and race completion message.
20. Implement a race countdown system displaying 3, 2, 1 and GO before starting the race.
21. Enable player and AI car movement after the countdown finishes and start the race timer.
22. Detect lap completion and update the lap counter until the required number of laps is completed.
23. Display the race completion message when the player finishes the required laps.
24. Test the complete game, identify movement and collision problems, adjust vehicle physics and steering values, and improve AI waypoint navigation.
25. Build and export the completed racing game for PC.

## 2. Player Car Movement Algorithm

1. Start the player car controller.
2. Read keyboard inputs from the player.
3. If W is pressed, accelerate the car.
4. If S is pressed, apply braking or reverse movement.
5. If A is pressed, steer the car left.
6. If D is pressed, steer the car right.
7. If Space is pressed, apply the handbrake.
8. Adjust steering based on vehicle speed.
9. Apply motor torque and steering to the WheelColliders.
10. Update the visible wheel positions.
11. Repeat until the race ends.

## 3. AI Car Navigation Algorithm

1. Start the AI controller.
2. Load the predefined waypoint positions.
3. Identify the current target waypoint.
4. Calculate the direction and distance between the AI car and the target waypoint.
5. Rotate the AI car towards the target direction.
6. Move the AI car towards the waypoint.
7. Reduce speed when approaching a waypoint.
8. Check whether the AI car has reached the target.
9. If reached, select the next waypoint.
10. If the last waypoint is reached, return to the first waypoint.
11. Repeat until the race ends.

## 4. Lap Counting Algorithm

1. Start the lap management system.
2. Initialize the lap counter to zero.
3. Wait for the race countdown to finish.
4. Detect the player car entering the finish-line trigger.
5. Check whether the player has already been counted during the current crossing.
6. If not counted, increment the lap counter by one.
7. Update the lap display.
8. Check whether the required number of laps has been completed.
9. If completed, stop the race timer and display the race completion message.
10. Otherwise, continue the race.

## 5. Overall Game Flow

1. Start the game.
2. Initialize the racing scene, track and cars.
3. Initialize the player and AI controllers.
4. Display the race countdown.
5. Start the race and timer.
6. Read player keyboard inputs and control the player car.
7. Move the AI car along the waypoint path.
8. Update the camera and speedometer.
9. Check whether the player crosses the finish line.
10. If the player crosses the finish line, increment the lap counter.
11. Check whether the required number of laps is completed.
12. If the required laps are not completed, continue the race.
13. If the required laps are completed, stop the timer and display the race completion message.
14. End the game.

## 6. Expected Output

- A 3D rectangular racing circuit with road markings and barriers.
- A controllable player racing car.
- An AI opponent that follows the circuit using waypoints.
- Smooth acceleration, braking, reverse and steering.
- A camera that follows the player car.
- A real-time speedometer.
- A race countdown and timer.
- Automatic lap counting.
- A race completion screen.
```  
### Program:
```

/* ============================================================
   PROGRAM 1: CarController.cs
   Player car movement, steering, acceleration and braking
   ============================================================ */

using UnityEngine;

public class CarController : MonoBehaviour
{
    public WheelCollider frontLeft;
    public WheelCollider frontRight;
    public WheelCollider rearLeft;
    public WheelCollider rearRight;

    public Transform wheelFL;
    public Transform wheelFR;
    public Transform wheelRL;
    public Transform wheelRR;

    public float motorTorque = 350f;
    public float reverseTorque = 180f;
    public float brakeForce = 3000f;
    public float maxSpeed = 25f;
    public float maxReverseSpeed = 8f;
    public float accelerationRate = 400f;

    public float maxSteerAngle = 12f;
    public float highSpeedSteerAngle = 6f;
    public float steeringSmoothness = 70f;

    private Rigidbody rb;
    private float horizontalInput;
    private float verticalInput;
    private float currentMotorTorque;
    private float currentSteerAngle;
    private float currentBrakeForce;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
        rb.centerOfMass = new Vector3(0f, -0.4f, 0f);
    }

    void Update()
    {
        horizontalInput = Input.GetAxis("Horizontal");
        verticalInput = Input.GetAxis("Vertical");
    }

    void FixedUpdate()
    {
        MoveCar();
        SteerCar();
        ApplyBrakes();
        UpdateWheelPositions();
    }

    void MoveCar()
    {
        float speed = Vector3.Dot(rb.velocity, transform.forward);

        float targetTorque = 0f;
        currentBrakeForce = 0f;

        if (verticalInput > 0.1f)
        {
            if (speed < -0.5f)
                currentBrakeForce = brakeForce;
            else if (speed < maxSpeed)
                targetTorque = verticalInput * motorTorque;
        }
        else if (verticalInput < -0.1f)
        {
            if (speed > 0.5f)
                currentBrakeForce = brakeForce;
            else if (speed > -maxReverseSpeed)
                targetTorque = verticalInput * reverseTorque;
        }

        currentMotorTorque = Mathf.MoveTowards(
            currentMotorTorque,
            targetTorque,
            accelerationRate * Time.fixedDeltaTime
        );

        frontLeft.motorTorque = 0f;
        frontRight.motorTorque = 0f;

        rearLeft.motorTorque = currentMotorTorque;
        rearRight.motorTorque = currentMotorTorque;
    }

    void SteerCar()
    {
        float speed = rb.velocity.magnitude;
        float speedFactor = Mathf.Clamp01(speed / maxSpeed);

        float allowedAngle = Mathf.Lerp(
            maxSteerAngle,
            highSpeedSteerAngle,
            speedFactor
        );

        float targetAngle = -horizontalInput * allowedAngle;

        currentSteerAngle = Mathf.MoveTowards(
            currentSteerAngle,
            targetAngle,
            steeringSmoothness * Time.fixedDeltaTime
        );

        frontLeft.steerAngle = currentSteerAngle;
        frontRight.steerAngle = currentSteerAngle;
    }

    void ApplyBrakes()
    {
        float brake = currentBrakeForce;

        if (Input.GetKey(KeyCode.Space))
            brake = brakeForce;

        frontLeft.brakeTorque = brake;
        frontRight.brakeTorque = brake;
        rearLeft.brakeTorque = brake;
        rearRight.brakeTorque = brake;
    }

    void UpdateWheelPositions()
    {
        UpdateWheel(frontLeft, wheelFL);
        UpdateWheel(frontRight, wheelFR);
        UpdateWheel(rearLeft, wheelRL);
        UpdateWheel(rearRight, wheelRR);
    }

    void UpdateWheel(WheelCollider collider, Transform wheel)
    {
        if (collider == null || wheel == null)
            return;

        Vector3 position;
        Quaternion rotation;

        collider.GetWorldPose(out position, out rotation);

        wheel.position = position;
        wheel.rotation = rotation * Quaternion.Euler(0f, 0f, 90f);
    }
}


/* ============================================================
   PROGRAM 2: CameraFollow.cs
   Camera follows the player car
   ============================================================ */

using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    public Transform target;

    public float distance = 10f;
    public float height = 6f;
    public float lookAhead = 4f;
    public float smoothSpeed = 5f;

    void LateUpdate()
    {
        if (target == null)
            return;

        Vector3 desiredPosition = target.TransformPoint(
            new Vector3(0f, height, -distance)
        );

        transform.position = Vector3.Lerp(
            transform.position,
            desiredPosition,
            smoothSpeed * Time.deltaTime
        );

        Vector3 lookPosition =
            target.position + target.forward * lookAhead;

        Quaternion desiredRotation = Quaternion.LookRotation(
            lookPosition - transform.position
        );

        transform.rotation = Quaternion.Lerp(
            transform.rotation,
            desiredRotation,
            smoothSpeed * Time.deltaTime
        );
    }
}


/* ============================================================
   PROGRAM 3: Speedometer.cs
   Displays player car speed in KM/H
   ============================================================ */

using UnityEngine;
using TMPro;

public class Speedometer : MonoBehaviour
{
    public Rigidbody carRigidbody;
    public TextMeshProUGUI speedText;

    void Update()
    {
        if (carRigidbody == null || speedText == null)
            return;

        float speed = carRigidbody.velocity.magnitude * 3.6f;

        speedText.text = "SPEED: " +
                         Mathf.RoundToInt(speed) +
                         " KM/H";
    }
}


/* ============================================================
   PROGRAM 4: AIController.cs
   AI opponent follows the waypoint circuit
   ============================================================ */

using UnityEngine;

public class AIController : MonoBehaviour
{
    public Transform[] waypoints;

    public float speed = 3.5f;
    public float turnSpeed = 180f;
    public float reachDistance = 1.5f;
    public float slowDownDistance = 5f;

    private int currentWaypoint = 0;
    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();

        if (rb == null)
        {
            Debug.LogError("AICar Rigidbody is missing!");
            enabled = false;
            return;
        }

        rb.centerOfMass = new Vector3(0f, -0.3f, 0f);
    }

    void FixedUpdate()
    {
        if (waypoints == null || waypoints.Length == 0)
            return;

        MoveTowardsWaypoint();
    }

    void MoveTowardsWaypoint()
    {
        int safety = 0;

        while (safety < waypoints.Length)
        {
            if (waypoints[currentWaypoint] == null)
                return;

            Vector3 targetPosition =
                waypoints[currentWaypoint].position;

            targetPosition.y = rb.position.y;

            float distance = Vector3.Distance(
                rb.position,
                targetPosition
            );

            if (distance > reachDistance)
                break;

            currentWaypoint++;

            if (currentWaypoint >= waypoints.Length)
                currentWaypoint = 0;

            safety++;
        }

        Vector3 direction =
            waypoints[currentWaypoint].position - rb.position;

        direction.y = 0f;

        if (direction.sqrMagnitude < 0.01f)
            return;

        Quaternion targetRotation =
            Quaternion.LookRotation(direction.normalized);

        Quaternion newRotation = Quaternion.RotateTowards(
            rb.rotation,
            targetRotation,
            turnSpeed * Time.fixedDeltaTime
        );

        rb.MoveRotation(newRotation);

        float currentSpeed = speed;
        float distanceToWaypoint = direction.magnitude;

        if (distanceToWaypoint < slowDownDistance)
        {
            currentSpeed = Mathf.Lerp(
                1.5f,
                speed,
                distanceToWaypoint / slowDownDistance
            );
        }

        Vector3 movement =
            direction.normalized *
            currentSpeed *
            Time.fixedDeltaTime;

        rb.MovePosition(rb.position + movement);
    }
}


/* ============================================================
   PROGRAM 5: LapManager.cs
   Manages laps, race timer and race completion
   ============================================================ */

using UnityEngine;
using TMPro;

public class LapManager : MonoBehaviour
{
    public TextMeshProUGUI lapText;
    public TextMeshProUGUI timerText;
    public TextMeshProUGUI finishText;

    public int totalLaps = 3;

    private int currentLap = 0;
    private float raceTime = 0f;
    private bool raceStarted = false;
    private bool raceFinished = false;

    void Start()
    {
        UpdateLapText();

        if (finishText != null)
            finishText.text = "";

        if (timerText != null)
            timerText.text = "TIME: 00:00";
    }

    void Update()
    {
        if (!raceStarted || raceFinished)
            return;

        raceTime += Time.deltaTime;

        int minutes = Mathf.FloorToInt(raceTime / 60f);
        int seconds = Mathf.FloorToInt(raceTime % 60f);

        if (timerText != null)
        {
            timerText.text = "TIME: " +
                             minutes.ToString("00") + ":" +
                             seconds.ToString("00");
        }
    }

    public void StartRace()
    {
        raceStarted = true;
    }

    public void CompleteLap()
    {
        if (!raceStarted || raceFinished)
            return;

        currentLap++;
        UpdateLapText();

        if (currentLap >= totalLaps)
        {
            raceFinished = true;

            if (finishText != null)
                finishText.text = "RACE FINISHED!";
        }
    }

    void UpdateLapText()
    {
        if (lapText != null)
        {
            lapText.text = "LAP: " +
                           currentLap + " / " +
                           totalLaps;
        }
    }
}


/* ============================================================
   PROGRAM 6: FinishLineTrigger.cs
   Detects player car crossing the finish line
   ============================================================ */

using UnityEngine;
using System.Collections.Generic;

public class FinishLineTrigger : MonoBehaviour
{
    public LapManager lapManager;

    private HashSet<Collider> playerColliders =
        new HashSet<Collider>();

    private bool lapCounted = false;

    private void OnTriggerEnter(Collider other)
    {
        Rigidbody carRigidbody =
            other.GetComponentInParent<Rigidbody>();

        if (carRigidbody == null)
            return;

        if (!carRigidbody.CompareTag("Player"))
            return;

        playerColliders.Add(other);

        if (!lapCounted)
        {
            lapCounted = true;

            if (lapManager != null)
            {
                lapManager.CompleteLap();
                Debug.Log("Lap counted once!");
            }
            else
            {
                Debug.LogError("LapManager is not assigned!");
            }
        }
    }

    private void OnTriggerExit(Collider other)
    {
        Rigidbody carRigidbody =
            other.GetComponentInParent<Rigidbody>();

        if (carRigidbody == null)
            return;

        if (!carRigidbody.CompareTag("Player"))
            return;

        playerColliders.Remove(other);

        if (playerColliders.Count == 0)
        {
            lapCounted = false;
        }
    }
}


/* ============================================================
   PROGRAM 7: RaceCountdown.cs
   Displays 3, 2, 1, GO and starts the race
   ============================================================ */

using UnityEngine;
using TMPro;
using System.Collections;

public class RaceCountdown : MonoBehaviour
{
    public TextMeshProUGUI countdownText;

    public CarController playerController;
    public AIController aiController;
    public LapManager lapManager;

    void Start()
    {
        StartCoroutine(StartCountdown());
    }

    IEnumerator StartCountdown()
    {
        if (playerController != null)
            playerController.enabled = false;

        if (aiController != null)
            aiController.enabled = false;

        countdownText.text = "3";
        yield return new WaitForSeconds(1f);

        countdownText.text = "2";
        yield return new WaitForSeconds(1f);

        countdownText.text = "1";
        yield return new WaitForSeconds(1f);

        countdownText.text = "GO!";

        if (playerController != null)
            playerController.enabled = true;

        if (aiController != null)
            aiController.enabled = true;

        if (lapManager != null)
            lapManager.StartRace();

        yield return new WaitForSeconds(1f);

        countdownText.text = "";
    }
}

```
### Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3bd1d30b-bfd9-4004-b6f6-912e73634829" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/13b19082-59d6-4957-803a-31904c9a9654" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/587b5d87-2e95-4157-a91a-1050e3a94aa7" />


### Result:
Thus, a 3D Cartoon Circuit Racing Game was developed successfully using Unity 3D and C#. The game includes player-controlled vehicle movement, an AI opponent, a racing track, speedometer, countdown, lap counting and race timer.


