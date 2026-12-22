# Google Drive Folder Setup Guide

To create apps and upload knowledge to DeSciX, you need to register a Google Drive folder. This folder will be used to store your app documents and knowledge bases. You maintain full ownership of the folder and can revoke DeSciX access at any time.

DeSciX reaches your Drive as its own service account. You give it access by sharing a folder with the DeSciX Drive share address, **`drive@descix.net`**, a Google Group whose only member is that service account. The PWA's **Drive Settings** page shows this address with a copy button, and every "not shared" error names it.

## Step-by-Step Instructions

### Step 1: Create a Folder in Your Google Drive

1. Go to [Google Drive](https://drive.google.com)
2. Click **"New"** → **"Folder"**
3. Name your folder (e.g., "MyDeSciXProjects" or "DeSciX Knowledge")
4. Click **"Create"**

### Step 2: Share Folder with DeSciX

1. Right-click on the folder you just created
2. Select **"Share"**
3. In the "Add people and groups" field, enter: **`drive@descix.net`** (copy it from **Drive Settings** in the PWA)
4. Set the permission to **"Editor"** (not Viewer)
5. **Uncheck** "Notify people" (optional – DeSciX doesn't need email notifications)
6. Click **"Share"**

**Important**: DeSciX needs **Editor** access on a folder you register (not Viewer) so it can create subfolders and upload files on your behalf. A single file you only want DeSciX to read as a knowledge-base source needs **Viewer**.

### Step 3: Get the Folder Link

1. Right-click on the folder
2. Select **"Get link"** or **"Share"**
3. Click **"Copy link"**
4. The link will look like: `https://drive.google.com/drive/folders/1ABC123xyz...`

Alternatively, you can copy just the folder ID from the URL:
- The folder ID is the long string after `/folders/` in the URL
- Example: If the URL is `https://drive.google.com/drive/folders/1ABC123xyz`, the folder ID is `1ABC123xyz`

### Step 4: Register Folder

Register your folder in the DeSciX PWA:

1. Log in to the DeSciX PWA (via Powch)
2. Open the user menu and choose **Drive Settings**
3. Paste the folder link (or folder ID) into the "Google Drive Folder URL or ID" field
4. Click **"Register Folder"** (**"Update Folder"** when a folder is already registered)
5. Wait for confirmation that the folder has been registered

After registration, your folder ID is stored in your user profile and will be used automatically when creating apps.

## Folder Structure

DeSciX uses a **user-owned folder model** where you maintain full ownership of your base folder. When you create an app, DeSciX automatically creates the necessary subfolder structure within your registered base folder.

### Automatic Folder Structure

When you create an app using `create_skeleton_app` (via CLI or API), DeSciX automatically creates this structure:

```
UserBaseFolder/                          # Your registered base folder (shared with drive@descix.net as Editor)
  └── {community_id}_{app_name}/        # App folder (auto-created by DeSciX)
      └── General/                       # Knowledge base folder (auto-created by DeSciX)
          ├── README.md                  # Your uploaded files
          ├── docs/                      # Subfolders supported
          └── code/                       # Any structure you prefer
```

**Example:**
```
MyDeSciXProjects/                        # Your base folder
  └── descix_agent/                      # App folder (community_id: daita, app_name: agent)
      └── General/                       # Default knowledge base
          ├── README.md
          ├── DeSciX_Platform_Architecture.md
          └── docs/
              └── ...
```

### Folder Naming Convention

- **App folder name**: `{community_id}_{app_name}` (e.g., `descix_agent`, `egpt_periodic`)
- **Knowledge base folder name**: `General` (default) or custom name you specify
- **File organization**: You can organize files however you want within the KB folder

## Benefits of User-Owned Folders

- **Full Control**: You own the folder and all its contents
- **Easy Management**: Use Google Drive's familiar interface to organize files
- **No Lock-in**: You can revoke DeSciX access anytime
- **Existing Content**: You can share folders that already contain documents
- **Privacy**: You control what DeSciX can access

## Revoking Access

If you want to revoke DeSciX access to your folder:

1. Go to Google Drive
2. Right-click on the folder
3. Select **"Share"**
4. Find `drive@descix.net` in the list
5. Click the dropdown next to it
6. Select **"Remove"**

**Note**: Revoking access will prevent DeSciX from:
- Creating new apps or knowledge bases
- Syncing files to GCS and Pinecone
- Accessing files for vectorization

However, existing data in Firestore, GCS, and Pinecone will remain (you can delete these separately if needed).

## Troubleshooting

### "DeSciX cannot access this folder"

The message is: "DeSciX cannot access this folder. In Drive, share it with drive@descix.net as Editor, then try again." followed by the folder id. Its error code is `DRIVE_NOT_SHARED`.

**Solution**: In Drive, share the folder with `drive@descix.net` as **Editor**, then register it again. For a single knowledge-base source file the message says file and Viewer: share that file with the same address as **Viewer**.

### "DeSciX can see this folder but not use it"

The message is: "DeSciX can see this folder but not use it: drive@descix.net needs Editor access. In Drive, change that access to Editor, then try again." followed by the folder id. Its error code is `DRIVE_NOT_SHARED`.

**Solution**: The folder is shared with the address as Viewer or Commenter. In Drive, change that access to **Editor**, then register it again.

### "Provided URL/ID is not a folder"

**Solution**: Make sure you copied the folder link, not a file link. Folder links contain `/folders/` in the URL.

### "User not found" or Authentication Error

**Solution**: Make sure you are logged in to the DeSciX PWA with an authenticated account (TOS accepted via Powch).

## Related Documentation

- [Creating Apps](community-apps.md) – App creation workflow
- [Platform Architecture](../../architecture/index.md) – Overall platform architecture
