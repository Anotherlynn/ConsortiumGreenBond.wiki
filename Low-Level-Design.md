# Object Model (Static Model)

**Object Description:**
While the use case diagram provides detailed attributes and services for entity classes such as enterprises, supervisors, and administrators, the following descriptions focus on other classes and objects.

1. **Object 1: User (User Class)**
- **Purpose:** Serves as an abstract class representing all system users, used for user information management.
- **Constraints:** Each user is uniquely identified by a UserCode, and the class allows for polymorphic inheritance with the possibility of multiple instances of specialized classes.
- **Persistence:** Objects of this class are persistent.

2. **Object 2: Bond (Bond Class)**
- **Purpose:** Encapsulates information related to individual bonds.
- **Constraints:** Multiple bond instances are allowed, but each bond instance must have a unique BondCode, and its attributes must also be unique.
- **Persistence:** Objects of this class are persistent.

3. **Object 3: Review Task (ReviewTasks Class)**
- **Purpose:** Manages the evaluation and review tasks associated with bond information.
- **Constraints:** Each review task is uniquely identified by a Code and is assigned to audit a specific bond from a company. Task execution is limited to supervisor accounts, and audit data submission is performed through enterprise accounts.
- **Durability:** Tasks persist from the initiation of the application until the completion of the review process.

4. **Object 4: Account (Account Class)**
- **Purpose:** Records fund usage status.
- **Constraints:** Only bonds that have undergone review and approval can become account objects. Each qualified bond from a company corresponds to an account object in the Account class.
- **Persistence:** Account objects are generated upon successful review.

5. **Object 5: Database (Database Class)**
- **Purpose:** Ensures data synchronization across all nodes in the blockchain network.
- **Constraints:** Identity must be one of supervisor, administrator, or enterprise node. Each blockchain node possesses a unique IP address, which must adhere to a specific format.
- **Persistence:** Database objects are persistent.