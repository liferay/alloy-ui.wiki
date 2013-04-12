# AlloyUI Workflow Migration

We used [Ant](http://ant.apache.org/) for a while, but as time goes by, faster build tools are made. So we're now moving to [Yogi Alloy](https://github.com/liferay/yogi-alloy), an extension of [Shifter](https://github.com/yui/shifter) and [Yogi](https://github.com/liferay/yogi-alloy), two awesome projects made by our friends at Yahoo!

Here you can find a compatility table for all automated tasks that you used to use.

<table>
    <thead>
        <tr>
            <th>v1.5</th>
            <th>v2.0</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>ant all</code></td>
            <td><code>ya init</code></td>
        </tr>
        <tr>
            <td><code>ant deploy</code></td>
            <td><code>ya init</code></td>
        </tr>
        <tr>
            <td><code>ant build-doc</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-aui</code></td>
            <td><code>ya init</code></td>
        </tr>
        <tr>
            <td><code>ant build-gallery</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-gallery-templates</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant clean-gallery-templates</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-gallery-components</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-gallery-modules</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-gallery-skins</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-components</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-modules</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant export-gallery</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant clean-module-src</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant create-module-list</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-skins-core</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-skins</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant clean-skin-src</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant generate-skin-src</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant clean</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant clean-release</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant init-yui</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant build-yui</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant export-yui</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant copyright-yui</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant release</code></td>
            <td><code>ya release</code></td>
        </tr>
        <tr>
            <td><code>ant release-full</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant release-minimal</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant version-aui</code></td>
            <td>No command available.</td>
        </tr>
        <tr>
            <td><code>ant remove-whitespace</code></td>
            <td>No command available.</td>
        </tr>
    </tbody>
</table>