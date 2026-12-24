The mimetype agent finds the MIME type of every file in an upload (for example text/x-c or application/zip). It is used by the upload option that skips files with particular MIME types (Admin > Customize > Skip MimeTypes from scanning). Run it with 'MIME-type Analysis' on the upload page.

Options (`mimetype -h`): `-C` run from the command line, `-c` configuration directory, `-i` initialize the database and exit, `-v` verbose, `-V` print the version.

<table>
  <tr>
    <td>Purpose</td>
    <td>test mimetype from command line</td>
  </tr>
  <tr>
    <td>Dependencies</td>
    <td></td>
  </tr>
</table>


<table>
  <tr>
    <td>Step</td>
    <td>Action</td>
    <td>Expected Results</td>
  </tr>
  <tr>
    <td>1.</td>
    <td>run /usr/local/share/fossology/mimetype/agent/mimetype Makefile -C</td>
    <td>get the mimetype report, looks like: text/plain : mimetype_pk=31 : Makefile</td>
  </tr>
</table>