# CloudsmithApi::SkillsPackageUploadRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**changelog** | **String** | The changes in this version of the skill or plugin, stored as the package&#39;s release notes. | [optional] 
**name** | **String** | The name of the skill or plugin: lowercase letters, digits and single hyphens, such as &#39;example-skill&#39;. When the package syncs, the name in its SKILL.md, or in .claude-plugin/plugin.json for a plugin, replaces this one. | 
**package_file** | **String** | The primary file for the package. | 
**release_notes** | **String** | The release notes for this package (if any). | [optional] 
**republish** | **BOOLEAN** | If true, the uploaded package will overwrite any others with the same attributes (e.g. same version); otherwise, it will be flagged as a duplicate. | [optional] 
**tags** | **String** | A comma-separated values list of tags to add to the package. | [optional] 
**version** | **String** | The version of the skill or plugin: a complete semantic version, such as &#39;1.0.0&#39;, or a full git commit SHA. When a plugin syncs, the version in its .claude-plugin/plugin.json, if it has one, replaces this one. | 


