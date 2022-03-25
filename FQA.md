# Browser Compatibility

## Enable File System Access API

MedTator requires [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API) (FSA API) to be supported by your web browser to read and save annotation files on your local disk. By default, the FSA API is enabled in the latest Google Chrome and other Chromium-based browsers. But due to various factors, the FSA API may not be enabled by default in other web browsers, and thus MedTator cannot work properly. To address this issue, you need to modify the setting to enable the FSA API.

For example, in the [Brave browser](https://brave.com/), according to the [Brave issue discussion](https://github.com/brave/brave-browser/issues/18979), you can enable the FSA API by the following steps:

1. Upgrade to the latest Brave and start it.
2. Navigate to `brave://flags`
3. In the search box type `file-system-access-api`
4. Change the File System API item's status to `Enabled`
5. Click on the `Relaunch` button

<table>
<tr>
  <td><img src="https://user-images.githubusercontent.com/387249/139891644-4dbffa86-d0cd-46cd-8159-eae1e3cb1c07.png" alt="file-system-access-api in Brave flags"></td>
  <td><img src="https://user-images.githubusercontent.com/387249/139891651-17689b41-dadb-40c4-a555-7f4f4d15cd71.png" alt="enable file-system-access-api in Brave flags"></td>
</tr>
</table>

Once the browser restarts, re-open MedTator. 
If the FSA API is enabled successfully, MedTator will show the user interface correctly.