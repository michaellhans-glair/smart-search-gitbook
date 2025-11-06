# User Management

The User Management page lets you view existing users and register new users under a fixed client (as configured in the environment variables).

#### 🔍 Viewing Users

You can view all registered users at:

📍 Go to the \[Users List]\(/admin/admin-cpdb-user/list)

From this page, you can:

* See all users and their associated metadata
* Click into a user to view details such as identifier and creation timestamp

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption><p>User Lists</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption><p>User Detail</p></figcaption></figure>

***

#### ➕ Creating a New User

To create a user:

1. Go to the \[Users List]\(/admin/admin-cpdb-user/list)
2. Click **"New User"**
3. Fill in the following field:
   * **Identifier**: A unique identifier for the user (e.g., `glchat_user`, `catapa_user`)
4. Submit the form to register the user

📌 **Note:**\
Users created via the AdminCP are automatically linked to a pre-configured client, defined by the environment variable in the backend.

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption><p>Create new User</p></figcaption></figure>
