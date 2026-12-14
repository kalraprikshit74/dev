<template>
  <div class="app-container">
     <div class="table-card">      
      <div class="plm-toolbar">
      <div class="plm-toolbar-actions">
        <button
          class="plm-icon-btn plm-delete-btn"
          title="Add Profile"
          aria-label="Add Profile"
          @click="Create_Group"
        >
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-plus"><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path d="M12 5l0 14" /><path d="M5 12l14 0" /></svg>
          Add Context Group
        </button>

        <button
          class="plm-icon-btn plm-restore-btn"
          title="Add Criteria"
          aria-label="Add Criteria"
          :disabled="SelectedRows.length === 0"
          @click="Add_Criteria"
        >
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-plus"><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path d="M12 5l0 14" /><path d="M5 12l14 0" /></svg>
          Add Criteria
        </button>
        <button
          class="plm-icon-btn plm-restore-btn"
          title="Add User"
          aria-label="Add User"
          :disabled="SelectedRows.length === 0"
          @click="Add_User"
        >
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-plus"><path stroke="none" d="M0 0h24v24H0z" fill="none" /><path d="M12 5l0 14" /><path d="M5 12l14 0" /></svg>
          Add User
        </button>
        </div>
      </div>
      <div style="height: 100%;">
      <div
          class="tables-container"
          :style="{
          '--left-panel': `${leftWidth}fr`,
          '--right-panel': `${100 - leftWidth}fr`}"
        >
      <div class="table" id="context-groups">
          <h3>Context Groups</h3>

          <table class="custom-table">
            <colgroup>
              <col
                v-for="(header, index) in headers_Groups"
                :key="header.key"
                :style="{ width: `${groupsWidths[index]}px` }"
              />
            </colgroup>

            <thead>
                <tr>
                  <!-- Checkbox header -->
                  <th class="checkbox-column"></th>

                  <!-- Group headers -->
                  <th
                    v-for="(header, index) in headers_Groups"
                    :key="header.key"
                  >
                    {{ header.label }}

                    <span
                      class="column-resizer"
                      @pointerdown.stop="
                        startResize($event, index, groupsWidths)
                      "
                    ></span>
                  </th>
                </tr>
              </thead>

              <tbody>
                <!-- Group rows -->
                <tr
                  v-for="row in contextGroups"
                  :key="row.uri"
                  @click="toggleGroupSelection(row.uri)"
                  :class="{
                    'selected-row': SelectedRows.includes(row.uri)
                  }"
                >
                  <td class="checkbox-cell">
                    <input
                      type="checkbox"
                      :value="row.uri"
                      :checked="SelectedRows.includes(row.uri)"
                      class="custom-checkbox"
                      @click.stop="get_Group(row.uri)"
                      @change="selectGroup(row.uri, $event.target.checked)"
                    />
                  </td>

                  <!-- Group details -->
                  <td>{{ row.title }}</td>
                  <td>{{ row.description }}</td>
                  <td>{{ row.uri }}</td>
                </tr>

                <!-- Empty state -->
                <tr v-if="contextGroups.length === 0">
                  <td
                    :colspan="headers_Groups.length + 1"
                    class="empty-state"
                  >
                    <span class="empty-state-content">
                      No Groups found
                    </span>
                  </td>
                </tr>
              </tbody>
          </table>
        </div>
          <div
          class="layout-splitter layout-splitter--vertical"
          role="separator"
          aria-orientation="vertical"
          aria-label="Resize Context Groups and sidebar"
          @pointerdown="startPanelResize($event, 'vertical')"
        ></div>

        <div class="side-container" :style="{
        '--criteria-panel': `${criteriaHeight}fr`,
        '--users-panel': `${100 - criteriaHeight}fr`
        }">
        <div class="table" id="access-criteria">
        <h3>Access Criteria</h3>

        <table class="custom-table">
          <colgroup>
            <col
              v-for="(header, index) in headers_Criteria"
              :key="header.key"
              :style="{ width: `${criteriaWidths[index]}px` }"
            />
          </colgroup>

          <thead>
            <tr>
              <th
                v-for="(header, index) in headers_Criteria"
                :key="header.key"
              >
                {{ header.label }}

                <span
                  class="column-resizer"
                  @pointerdown.stop="
                    startResize($event, index, criteriaWidths)
                  "
                ></span>
              </th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="(row,index) in GroupData" :key="index">

                  <!-- Group details -->
                  <td>{{ row.role }}</td>
                  <td>{{ row.organization }}</td>
                  <td>{{ row.cs }}</td>
            </tr>
            <tr v-if="GroupData.length===0">
              <td
                :colspan="headers_Criteria.length"
                class="empty-state"
              >
                <span class="empty-state-content">
                  No access criteria found
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
       <div
      class="layout-splitter layout-splitter--horizontal"
      role="separator"
      aria-orientation="horizontal"
      aria-label="Resize Access Criteria and Users"
      @pointerdown="startPanelResize($event, 'horizontal')"
    ></div>
        <div class="table users-table-card" id="users">
        <h3 class="users-table-title">Users</h3>

        <table class="custom-table users-table">
          <colgroup>
            <col
              v-for="(header, index) in headers_Users"
              :key="header.key"
              :style="{ width: `${usersWidths[index]}px` }"
            />
          </colgroup>

          <thead>
            <tr>
              <th
                v-for="(header, index) in headers_Users"
                :key="header.key"
              >
                {{ header.label }}

                <span
                  class="column-resizer"
                  @pointerdown.stop="
                    startResize($event, index, usersWidths)
                  "
                ></span>
              </th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="(row,index) in UserData" :key="index">
                  <!-- Group details -->
                  <td class="user-name">{{ row.name }}</td>
            </tr>
            <tr v-if="UserData.length===0">
              <td
                :colspan="headers_Users.length"
                class="empty-state"
              >
                <span class="empty-state-content">
                  No users found
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
        </div>
        </div>
      </div>

    </div>

<!-- for Add group -->

    <div v-if="showCreateGroup" class="group-modal-overlay" @click.self="Cancel_Create_Group">
  <div class="group-modal" role="dialog" aria-modal="true" aria-labelledby="group-modal-title">

    <!-- Header -->
    <div class="group-modal-header">
      <span id="group-modal-title">Create Group</span>
    </div>

    <!-- Form -->
    <form class="group-modal-body" @submit.prevent="Confirm_Create_Group">

      <div class="group-form-row">
        <label for="group-title">Title <span class="required">*</span></label>

        <div class="group-title-input">
          <span class="group-prefix">SG_</span>
          <input
            id="group-title"
            v-model="groupTitle"
            type="text"
            maxlength="125"
            required
            autofocus
            autocomplete="off"
            placeholder="Enter title"
          />
        </div>
      </div>

      <div class="group-form-row">
        <label for="group-description">Description</label>
        <textarea
          id="group-description"
          v-model="groupDescription"
          rows="2"
          placeholder="Enter description"
        ></textarea>
      </div>

      <!-- Footer -->
      <div class="group-modal-footer">
        <button type="submit" class="group-btn group-btn-ok" :disabled="isCreating">
          {{ isCreating ? 'Creating...' : 'OK' }}
        </button>

        <button
          type="button"
          class="group-btn group-btn-cancel"
          @click="Cancel_Create_Group"
          :disabled="isCreating"
        >
          Cancel
        </button>
      </div>

    </form>
  </div>
</div>

<!-- for Add criteria -->
    <div v-if="showAddCriteria" class="group-modal-overlay" @click.self="Cancel_Add_Criteria">
  <div class="group-modal" role="dialog" aria-modal="true" aria-labelledby="group-modal-title">

    <!-- Header -->
    <div class="group-modal-header">
      <span id="group-modal-title">Add Criteria</span>
    </div>

    <!-- Form -->
    <form class="group-modal-body" @submit.prevent="Confirm_Add_Criteria">

      <div class="group-form-row">
        <label for="Criteria-Role">Role <span class="required">*</span></label>

        <div class="group-title-input">
          <select
            id="Criteria-Role"
            v-model="Role"
            required
            :autofocus="off">
            <option value="VPLMCreator">Author</option>
            <option value="VPLMExperimenter">Contributor</option>
            <option value="VPLMProjectAdministrator">Owner</option>
            <option value="VPLMProjectLeader">Leader</option>
            <option value="VPLMViewer">Reader</option>
          </select>
        </div>
      </div>
      <div class="group-form-row autocomplete flexbox" ref="autocompleteRef" >
        <label for="Criteria-Organization">Organization <span class="required">*</span></label>
        <input
          id="Criteria-Organization"
          v-model="Organization"
          type="text"
          @input="onSearchInput"
          @blur="handleBlur"
          autofocus
          required
          autocomplete="off"
          placeholder="Enter Organization"
        ></input>
        <ul v-if="showSuggestions && suggestions.length" class="suggestion-list">
          <li
            v-for="item in suggestions"
            :key="item.id"
            @mousedown.prevent="selectSuggestion(item)"
          >
            {{ item.name }}
          </li>
        </ul>
      </div>
      <div class="group-form-row autocomplete">
        <label for="Criteria-Collaborative_Space">CS <span class="required">*</span></label>
        <input
        id="Criteria-Collaborative_Space"
        v-model="csSearchText"
        type="text"
        required
        autocomplete="off"
        placeholder="Enter Collaborative Space"
        @input="onCSSearchInput"
        @blur="handleCSBlur"
      />

      <ul v-if="showCSSuggestions && csSuggestions.length" class="suggestion-list">
        <li
          v-for="item in csSuggestions"
          :key="item.pid"
          @mousedown.prevent="selectCSSuggestion(item)"
        >
          {{ item.name }}
        </li>
      </ul>
      </div>

      <!-- Footer -->
      <div class="group-modal-footer">
        <button type="submit" class="group-btn group-btn-ok" :disabled="isCreating">
          {{ isCreating ? 'Creating...' : 'OK' }}
        </button>

        <button
          type="button"
          class="group-btn group-btn-cancel"
          @click="Cancel_Add_Criteria"
          :disabled="isCreating"
        >
          Cancel
        </button>
      </div>

    </form>
  </div>
</div>
<!-- for Add user -->

    <div v-if="showAddUser" class="group-modal-overlay" @click.self="Cancel_Add_User">
  <div class="group-modal" role="dialog" aria-modal="true" aria-labelledby="group-modal-title">

    <!-- Header -->
    <div class="group-modal-header">
      <span id="group-modal-title">Add User</span>
    </div>

    <!-- Form -->
    <form class="group-modal-body" @submit.prevent="Confirm_Add_User">
      <div class="group-form-row">
        <label for="group-title">User Name <span class="required">*</span></label>
        <div class="group-title-input">
          <input
            id="group-title"
            v-model="Username"
            type="text"
            autofocus
            required
            autocomplete="off"
            placeholder="Enter User Name"
          />
        </div>
      </div>

      <!-- Footer -->
      <div class="group-modal-footer">
        <button type="submit" class="group-btn group-btn-ok" :disabled="isCreating">
          {{ isCreating ? 'Creating...' : 'OK' }}
        </button>

        <button
          type="button"
          class="group-btn group-btn-cancel"
          @click="Cancel_Add_User"
          :disabled="isCreating"
        >
          Cancel
        </button>
      </div>

    </form>
  </div>
</div>
<Transition name="toast">
  <div v-if="showToast" class="bottom-toast">
    {{ toastMessage }}
  </div>
</Transition>
</div>
    
</template>

<script setup>
import { ref, onMounted,onBeforeUnmount,isRef } from 'vue';
import './table.css'
const SecurityContext=ref('');
const ENO_CSRF_TOKEN=ref('');
const url = ref('');
const contextGroups = ref([]);
const showCreateGroup = ref(false)
const showAddCriteria= ref(false);
const showAddUser= ref(false);
const GroupName = ref("");
const groupTitle = ref('');
const Username = ref('')
const groupDescription = ref('');
const Role = ref("VPLMViewer")
const Organization = ref('')
const SelectedRows = ref([]);
const isCreating = ref(false);
const GroupData = ref([]);
const UserData = ref([]);
const suggestions = ref([]);
const showSuggestions = ref(false);
const selectedOrganization = ref(null);
let searchRequestId = 0;
const csSearchText = ref("");
const csSuggestions = ref([]);
const showCSSuggestions = ref(false);
const selectedCS = ref(null);
let csRequestId = 0;

const headers_Groups = ref([
  { key: 'title', label: 'Title' },
  { key: 'description', label: 'Description' },
  { key: 'uri', label: 'UUID' },
]);
const headers_Criteria = ref([
  { key: 'role', label: 'Role' },
  { key: 'organization', label: 'Organization' },
  { key: 'cs', label: 'Collaborative_Space' },

]);
const headers_Users = ref([
  { key: 'name', label: 'User Name' },
]);

const leftWidth = ref(44)
const criteriaHeight = ref(50)

let panelResizeState = null

const startPanelResize = (event, direction) => {
  if (event.button !== 0) return

  event.preventDefault()

  panelResizeState = {
    direction,
    startX: event.clientX,
    startY: event.clientY,
    initialLeftWidth: leftWidth.value,
    initialCriteriaHeight: criteriaHeight.value,
    container: event.currentTarget.parentElement
  }

  document.body.classList.toggle(
    'plm-resizing',
    direction === 'vertical'
  )
  document.body.classList.toggle(
    'plm-resizing-height',
    direction === 'horizontal'
  )

  window.addEventListener('pointermove', onPanelResize)
  window.addEventListener('pointerup', stopPanelResize)
  window.addEventListener('pointercancel', stopPanelResize)
}

const onPanelResize = (event) => {
  if (!panelResizeState) return

  const state = panelResizeState
  const rect = state.container.getBoundingClientRect()

  if (state.direction === 'vertical') {
    if (!rect.width) return

    const delta = event.clientX - state.startX
    const deltaPercent = (delta / rect.width) * 100

    // Keep both panels usable
    leftWidth.value = Math.max(
      25,
      Math.min(70, state.initialLeftWidth + deltaPercent)
    )
  }

  if (state.direction === 'horizontal') {
    if (!rect.height) return

    const delta = event.clientY - state.startY
    const deltaPercent = (delta / rect.height) * 100

    criteriaHeight.value = Math.max(
      20,
      Math.min(80, state.initialCriteriaHeight + deltaPercent)
    )
  }
}

const stopPanelResize = () => {
  panelResizeState = null

  document.body.classList.remove(
    'plm-resizing',
    'plm-resizing-height'
  )

  window.removeEventListener('pointermove', onPanelResize)
  window.removeEventListener('pointerup', stopPanelResize)
  window.removeEventListener('pointercancel', stopPanelResize)
}

onBeforeUnmount(stopPanelResize)

const criteriaWidths = ref([180, 220, 220])
const groupsWidths = ref([26,180, 180, 220])
const usersWidths = ref([160, 220])

let resizeState = null

const startResize = (event, index, widthsRef) => {
  if (event.button !== 0) return

  event.preventDefault()
  event.stopPropagation()
  console.log('widthsRef:', widthsRef)
console.log('isRef:', isRef(widthsRef))
    if (widthsRef[index] === undefined) {
    console.error('Invalid column index:', index)
    return
  }
  resizeState = {
    index,
    startX: event.clientX,
    startWidth: widthsRef[index],
    widthsRef
  }

  document.body.classList.add('plm-resizing')

  window.addEventListener('pointermove', onResize)
  window.addEventListener('pointerup', stopResize)
  window.addEventListener('pointercancel', stopResize)
}

const onResize = (event) => {
  if (!resizeState) return

  const delta = event.clientX - resizeState.startX

  const newWidth = Math.max(
    60,
    resizeState.startWidth + delta
  )

  resizeState.widthsRef[resizeState.index] = newWidth
}

const stopResize = () => {
  if (!resizeState) return

  resizeState = null

  document.body.classList.remove('plm-resizing')

  window.removeEventListener('pointermove', onResize)
  window.removeEventListener('pointerup', stopResize)
  window.removeEventListener('pointercancel', stopResize)
}

onBeforeUnmount(stopResize)
const getServiceURL = async () => {
  return new Promise((resolve, reject) => {
    requirejs(["DS/i3DXCompassServices/i3DXCompassServices"], (services) => {
      services.getServiceUrl({
        serviceName: "3DSpace",
        platformId: widget.getValue("x3dPlatformId"),
        onComplete(data) {
          resolve(data);
        },
        onFailure(error) {
          console.error(`Error: ${JSON.stringify(error)}`); // Replaced legacy LOG
          reject(error);
        },
      });
    });
  });
};

/**
 * Sends an authenticated request via Dassault Systèmes WAFData
 * @param {string} endpoint - The API endpoint suffix (e.g., '/resources/data')
 * @param {string} methodType - HTTP Method (e.g., 'GET', 'POST')
 */
const sendSimpleRequest = async (url2,Type)=> {
            const apiUrl =url.value+url2;
            return new Promise((resolve, reject) => {
            requirejs( ["DS/WAFData/WAFData"], function (WAFData) {
              WAFData.authenticatedRequest(apiUrl, {
                  method: Type,
                  timeout: 600000,
                  headers: {
                    "Content-Type": "application/json",
                    SecurityContext: SecurityContext.value,
                    ENO_CSRF_TOKEN: ENO_CSRF_TOKEN.value
                  },
                  crossOrigin: true,
                  type: "json",
                  onComplete (dataResp) {
                    resolve(dataResp);
                  },
                  onFailure (error) {
                    reject(JSON.stringify(error));
                  },
                });
              });
            } );
          };

const sendRequestWithBody = async (url2,reqBody,Type)=> {
  return new Promise((resolve, reject) => {
              requirejs( ["DS/WAFData/WAFData"], function (WAFData) {
                const apiUrl =url.value+url2;
                  WAFData.authenticatedRequest(apiUrl, {
                    method: Type,
                    timeout: 600000,
                    headers: {
                    "Content-Type": "application/json",
                    SecurityContext: SecurityContext.value,
                    ENO_CSRF_TOKEN: ENO_CSRF_TOKEN.value
                  },
                    crossOrigin: true,
                    type: "json",
                    data: JSON.stringify(reqBody),
                    onComplete (dataResp) {
                      resolve(dataResp);
                    },
                    onFailure (error) {
                      reject(error);
                    },
                  });
                });
              } );
};
  onMounted(async () => {
    url.value = await getServiceURL();
    console.log("inside mounted")
    const sc = await sendSimpleRequest("/resources/pno/person/getsecuritycontext","GET");
    SecurityContext.value = sc.SecurityContext;
    console.log("after sc")
    const CSRF = await sendSimpleRequest("/resources/v1/application/CSRF","GET");
    ENO_CSRF_TOKEN.value = CSRF.csrf.value;
    const data = await sendSimpleRequest("/resources/modeler/pno/group?pattern=SG_*&select=title&select=description&select=uri","GET");
    contextGroups.value = data.groups;
    console.log("context group is:",contextGroups.value)
});


widget.addEvent("onRefresh", async() => {
  window.location.reload();
});
function Add_Criteria(){
  Role.value = 'VPLMViewer'
  Organization.value = ''
  csSearchText.value = ''
  showAddCriteria.value= true
}
function Cancel_Add_Criteria() {
  if (isCreating.value) return
  showAddCriteria.value= false
  Role.value = 'VPLMViewer'
  Organization.value = ''
  csSearchText.value = ''
}
function Create_Group() {
  groupTitle.value = ''
  groupDescription.value = ''
  showCreateGroup.value = true
}
function Cancel_Create_Group() {
  if (isCreating.value) return

  showCreateGroup.value = false
  groupTitle.value = ''
  groupDescription.value = ''
}

function Add_User() {
  Username.value = ''
  showAddUser.value = true
}
function Cancel_Add_User() {
  if (isCreating.value) return
  showAddUser.value = false
  Username.value = ''
}


// Call API when OK is clicked
async function Confirm_Create_Group() {
  const title = `SG_${groupTitle.value.trim()}`
  console.log("title is:",title)
  // Validate mandatory title
  if (!groupTitle.value.trim()) {
    alert('Title is mandatory.')
    return
  }

if (title.length > 128) {
    alert('Title cannot exceed 128 characters.')
    return
  }

  const payload = {
     "groups": [
    {
    "title": title,
    "description": groupDescription.value.trim()
    }
  ]
  }
  console.log("Before request:", JSON.stringify(payload))
  console.log("payload data:",payload)
  try {
    isCreating.value = true
    console.log(`Launching authenticated WAFData request for`);
        // 2. Await the promise returned by your utility function
        const response = await sendRequestWithBody("/resources/modeler/pno/group",payload,"POST")
        console.log("MKK WAFData request send ");
        console.log("MKK Response:",response.value);
        const data = await sendSimpleRequest("/resources/modeler/pno/group?pattern=SG_*&select=title&select=description&select=uri","GET");
        contextGroups.value = data.groups;
        console.log("context group is:",contextGroups.value)
        showCreateGroup.value = false
        groupTitle.value = ''
        groupDescription.value = ''
        isCreating.value = false
  }catch (error) {
    console.error("Authenticated network request failed:", error);
  }
};
async function get_Group(uri) {
  
  console.log("uri is:",uri);
    try {
        console.log("row selected:",SelectedRows)
        console.log(`Launching authenticated WAFData request for`);
    
        // 2. Await the promise returned by your utility function
        const response = await sendSimpleRequest(`/CustomService/custom/getGroup?uri=${uri}`,'GET'); 
        // 3. Update your local state with the returned data
        console.log("MKK WAFData request send ");
        GroupName.value = response[0].Group_name;
        GroupData.value=response[0].securitycontexts.map(context => ({
           ...context
        }));;
        
        console.log("GroupData is here:",GroupData.value);
        UserData.value = response[0].users;
        console.log("UserData is here:",UserData.value);
        UserData.value = UserData.value.map(user => ({
          name: user
        }));
        isCreating.value = false
  } catch (error) {
    console.error("Authenticated network request failed:", error);
  }
  
}
function selectGroup(uri, checked) {
  SelectedRows.value = checked ? [uri] : [];
}
function toggleGroupSelection(uri) {
  if (SelectedRows.value.includes(uri)) {
    SelectedRows.value = [];
  } else {
    SelectedRows.value = [uri];
      get_Group(uri);
  }


}
async function Confirm_Add_Criteria() {
  console.log("Role is :",Role);
  console.log("Organization is :",Organization);
  console.log("Cs  is :",csSearchText);

  const exists = GroupData.value.some(item => {
  console.log("Comparing row:", item);

  return (
    item.cs?.trim() === csSearchText.value?.trim() &&
    item.role?.trim() === Role.value?.trim() &&
    item.organization?.trim() === Organization.value?.trim()
  );
});

console.log("Match found:", exists);
    if (exists) {
      console.log("This combination already exists in the table.");
      showAddCriteria.value= false
      Role.value = 'VPLMViewer'
      Organization.value = ''
      csSearchText.value = ''
      showBottomToast("Role is already assigned");
      return;
    }
   try {
        isCreating.value = true
        console.log(`Launching authenticated WAFData request for`);
        // 2. Await the promise returned by your utility function
        const response = await sendSimpleRequest(`/CustomService/custom/addCriteria?role=${Role.value}&organization=${Organization.value}&cs=${csSearchText.value}&group=${GroupName.value}`,'GET'); 
        // 3. Update your local state with the returned data
        console.log("MKK WAFData request send ");
        console.log("MKK Response:",response.value);
        get_Group(SelectedRows.value)
        showAddCriteria.value= false
        Role.value = 'VPLMViewer'
        Organization.value = ''
        csSearchText.value = ''
        isCreating.value = false
   }catch (error) {
     console.error("Authenticated network request failed:", error);
   }
};
const showToast = ref(false);
const toastMessage = ref("");
let toastTimer;

function showBottomToast(message) {
  toastMessage.value = message;
  showToast.value = true;

  clearTimeout(toastTimer);

  toastTimer = setTimeout(() => {
    showToast.value = false;
  }, 3000);
}
async function Confirm_Add_User() {

    const payload = [
    {
      "op": "add",
      "field": "members",
      "value": Username.value
    }
  ]
  try {
    isCreating.value = true
    console.log(`Launching authenticated WAFData request for`);
        // 2. Await the promise returned by your utility function
        const response = await sendRequestWithBody(`/resources/modeler/pno/group/${SelectedRows.value}?select=title`,payload,"PATCH")
        console.log("MKK WAFData request send ");
        console.log("MKK Response:",response.value);
        get_Group(response.uri)
        showAddUser.value = false
        Username.value = ''
    isCreating.value = false
  }catch (error) {
    console.error("Authenticated network request failed:", error);
  }
};
function selectSuggestion(item) {
  selectedOrganization.value = item;
  Organization.value = item.name;
  suggestions.value = [];
  showSuggestions.value = false;
}

function handleBlur() {
  setTimeout(() => {
    if (!selectedOrganization.value) {
      Organization.value = "";
      suggestions.value = [];
      showSuggestions.value = false;
    }
  }, 150);
}
async function onSearchInput() {
  const query = `${Organization.value.trim()}*`;

  selectedOrganization.value = null;

  if (!query) {
    suggestions.value = [];
    showSuggestions.value = false;
    return;
  }

  const requestId = ++searchRequestId;

  try {
        console.log(`Launching authenticated WAFData request for`);
        // 2. Await the promise returned by your utility function
        const response = await sendSimpleRequest(`/resources/modeler/pno/organization?pattern=${query}`,"GET")
        console.log("MKK WAFData request send ");
        console.log("MKK Response:",response.value);
   
      if (requestId !== searchRequestId) return;

    // Extract the organizations array
      suggestions.value = response?.organizations ?? [];

    // Show dropdown only if organizations exist
      showSuggestions.value = suggestions.value.length > 0;
  } catch (error) {
    console.error("Authenticated network request failed:", error);
    suggestions.value = [];
    showSuggestions.value = false;
  }
}
async function onCSSearchInput() {
  const query = `${csSearchText.value.trim()}*`

  // Clear the previous selection when the user types again
  selectedCS.value = null;

  if (!query) {
    csSuggestions.value = [];
    showCSSuggestions.value = false;
    return;
  }

  const requestId = ++csRequestId;

  try {
    // Replace this URL with your actual CS API endpoint
    const response = await sendSimpleRequest(`/resources/modeler/pno/collabspace?pattern=${query}`,"GET");

    // Ignore outdated responses
    if (requestId !== csRequestId) return;

    // Change "collaborativeSpaces" to the actual response property
    csSuggestions.value = response?.collabspaces ?? [];
    showCSSuggestions.value = csSuggestions.value.length > 0;
  } catch (error) {
    console.error("Failed to fetch collaborative spaces:", error);
    csSuggestions.value = [];
    showCSSuggestions.value = false;
  }
}

function selectCSSuggestion(item) {
  selectedCS.value = item;
  csSearchText.value = item.name;
  csSuggestions.value = [];
  showCSSuggestions.value = false;
}

function handleCSBlur() {
  setTimeout(() => {
    if (!selectedCS.value) {
      csSearchText.value = "";
      csSuggestions.value = [];
      showCSSuggestions.value = false;
    }
  }, 150);
}
</script>
