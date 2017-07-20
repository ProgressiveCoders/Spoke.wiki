## Spoke Overview
### Organized by what technology, what that tech is and does in this project and where it is found in the code base

<!DOCTYPE html>
<html>
<head>
</head>
<body class="c15">
  <p class="c9"><span class="c4">The parts and what they do:</span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c1"><span class="c4"></span></p><a id="t.7e3d66481b9b0fabda0c62823a737202a2a50178"></a><a id="t.1"></a>
  <table class="c13">
    <tbody>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">What it is/does in this project</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Where you&#39;ll find it in the code</span></p>
        </td>
      </tr>
      <tr class="c14">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c9"><span class="c4">React</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Frontend</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Apollo</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Comes in Client and Server flavors. Talks to React and GraphQL. Use to inject responses to GraphQL queries and mutations into React component &quot;data&quot; prop. Caches query results.</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">See mapMutationsToProps and mapQueriesToProps, gql, component.props.data</span></p>
        </td>
      </tr>
      <tr class="c11">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">GraphQL</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span>Query language created by Facebook. Browse the GraphQL schema at</span> <span class="c10"><a class="c7" href="https://www.google.com/url?q=http://localhost:3000/graphql&amp;sa=D&amp;ust=1500515625101000&amp;usg=AFQjCNHfI98g_lpgZnyVLBu1oYgcvWGlfg">http://localhost:3000/graphql</a></span><span>&nbsp;&quot;Mutations&quot; = functions that perform custom create, update, delete operations. &quot;Queries&quot; = read operations. In schema, define types and arguments and</span> <span class="c12">map fields to their resolver functions.</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0"><span>. See</span> <span class="c10"><a class="c7" href="https://www.google.com/url?q=https://github.com/MoveOnOrg/Spoke/tree/master/src/server/api&amp;sa=D&amp;ust=1500515625102000&amp;usg=AFQjCNF5QX4Y59MyIjr3xmavXesanv-6HA">https://github.com/MoveOnOrg/Spoke/tree/master/src/server/api</a></span><span>&nbsp;for schemas and custom function</span> <span class="c10"><a class="c7" href="https://www.google.com/url?q=https://github.com/MoveOnOrg/Spoke/blob/master/src/server/api/lib/utils.js%23L3&amp;sa=D&amp;ust=1500515625103000&amp;usg=AFQjCNHMz6_SAsLGSkpBIBghqq674XB1mw">https://github.com/MoveOnOrg/Spoke/blob/master/src/server/api/lib/utils.js#L3</a></span><span class="c4">&nbsp;that maps fields from RethinkDB models to GraphQL schemata</span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">RethinkDB</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Document-based database. Uses its own query language, ReQL</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Thinky</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">ORM for RethinkDB</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">https://github.com/MoveOnOrg/Spoke/tree/master/src/server/models</span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Postgres (post-migration)</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Relational database</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Knex (post-migration)</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">ORM</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Express</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Lightweight Node.js app framework. Backend routing.</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">https://github.com/MoveOnOrg/Spoke/blob/master/src/server/index.js</span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Auth0</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Authentication API, with Passport middleware</span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Twilio</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Babel</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">Webpack</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">npm</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
      <tr class="c6">
        <td class="c8" colspan="1" rowspan="1">
          <p class="c0"><span class="c4">(deployment)</span></p>
        </td>
        <td class="c3" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
        <td class="c2" colspan="1" rowspan="1">
          <p class="c0 c5"><span class="c4"></span></p>
        </td>
      </tr>
    </tbody>
  </table>
  <p class="c1"><span class="c4"></span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c9"><span class="c4">Sample graphql query at localhost:3000/graphql</span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c9"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 193.33px;"><img alt="" src="images/image1.png" style="width: 624.00px; height: 193.33px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c9"><span class="c4">Sample graphQL mutation</span></p>
  <p class="c1"><span class="c4"></span></p>
  <p class="c9"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 158.67px;"><img alt="" src="images/image2.png" style="width: 624.00px; height: 158.67px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
</body>
</html>


