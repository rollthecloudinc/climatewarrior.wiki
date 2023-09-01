ClimateWarrior: Transform GitHub Into Your Eco-Friendly, Free Database
 
logo

Welcome to ClimateWarrior, an innovative, eco-conscious GitHub App that's currently in Alpha stage. ClimateWarrior enables you to use GitHub as a free data storage solution with automatic versioning and carbon tracking. With ClimateWarrior, you can write JSON to any GitHub repository. We aim to support a variety of media types, such as images, videos, PDFs, etc., in the future. Distributed across multiple low carbon geographies, ClimateWarrior is a climate-aware choice for your data storage needs and helps you track your Software Carbon Intensity (SCI).
Features
 

Eco-Friendly Data Storage: Utilize GitHub as your database, saving costs and harnessing the power of Git's version control, all while minimizing your carbon footprint.
Climate-Aware Distribution: Our REST API is spread across multiple low-carbon geographies, ensuring your data storage is as green as possible.
JSON Support: Currently, in Alpha stage, we support JSON with plans to include images, videos, PDFs, and more in the future.
Automatic Versioning: Leverage Git's powerful version control feature to keep track of your data changes.
Edge Proxies: Your API requests are handled by an edge proxy close to you, delegating compute to the data center within the geography with the lowest electricity grid carbon intensity.
Software Carbon Intensity (SCI) Tracking: Monitor your carbon footprint with each API request. The amount of carbon produced by every request is logged in AWS Opensearch and can be queried or viewed on a user-friendly dashboard.
Carbon Metrics Export: Share your green initiatives with stakeholders or utilize it as a marketing tool by exporting and publishing your logged carbon metrics.
Installation
 
To get started with ClimateWarrior, follow these easy steps:
Install the GitHub app to your repository.
Once installed, you'll receive an API key.
Use this API key to interact with the REST API.
Usage
 
Access your data using the REST API. For instance, to create a new JSON file:
POST /repos/:owner/:repo/contents/:path  
  
{  
  "message": "my new file",  
  "content": "base64_encoded_content",  
  "branch": "name_of_your_branch"  
}  
 
For more examples and detailed API documentation, please refer to our [API Docs](https://oai.azure.com/portal/15de48fc89c64b0eaed5282bdfe2c9a8/api-docs-url).
How it works
 
ClimateWarrior transforms your GitHub repository into a database while also being climate-aware. The REST API enables you to perform CRUD operations directly onto your repository. All changes are tracked by Git's versioning system, providing a comprehensive history of your data modifications. When you make a request, it goes to an edge proxy near you, which delegates compute to the data center with the lowest electricity grid carbon intensity within the geography.
Security
 
Your data's security is our topmost priority. Our API uses secure HTTPS connections and requires JSON Web Tokens (JWT) for all requests. This ensures that your data is always protected. Besides, by using GitHub, you can leverage their in-built security features.
Contribute
 
We welcome contributions! If you want to enhance ClimateWarrior, feel free to submit a pull request.
License
 
ClimateWarrior is available under the [MIT License](https://oai.azure.com/portal/15de48fc89c64b0eaed5282bdfe2c9a8/license-url).
Contact
 
For queries, suggestions, or just to say hello, please reach us at [hello@climatewarrior.com](mailto:hello@climatewarrior.com)