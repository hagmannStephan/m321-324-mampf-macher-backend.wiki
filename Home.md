# Work Journal
My tasks are to set up the project and do the recipe finder microservice

## 04.12.2025 (Stephan)
### Project Definition

- Backend project for "Mampf Macher"
- Allows for the following in a **microservice structure**:
   - online food store
      - display the food the user is able to buy in the online store (**microservice 1 (items store)**)
      - order food that is missing from your fridge to complete a recipe (**microservice 2 (checkout store)**)
   - recipe finder
      - recipes that include ingredients the customer wants to use (**microservice 3 (recipe finder)**)

#### Visualisation

<img width="1000" height="100%" alt="image" src="https://github.com/user-attachments/assets/91443749-c075-4c7e-b87a-0aa6d495e7cc" />

## 11.12.2025 (Stephan)


- Create backend with microservice structure
- Started planning the endpoints for the `recipe-finder-microservice` module
- Start implementing first endpoints in `recipe-finder-microservice`

### Endpoints for recipe-finder-microservice`

- GET `/hello` (Health check)
- GET `/ingredients` (List all possible ingredients)
- GET `/preferences` (List all possible preferences)
- GET `/recipe?ingredients="cucumber","carrot",...,preferences="vegetarian","no-lactose",...` (Get recipes for a certain mix of ingredients and preferences) (get returned in order of best match by ingredients (from many matching ingredients to just one matching ingredient), preferences have to be adhered to)
- GET `/recipe/{id}` (Get extended info for a certain recipe) (maybe with redirect URL to external provider)

### ERD for recipe-finder-microservice`

<img width="567" height="212" alt="mampf-macher-erd drawio" src="https://github.com/user-attachments/assets/08e94464-9b9c-494c-86a3-e0678e03113a" />

## 18.12.2025 (Stephan)

Today, I achieved the following:
- Create connection to Postgres-DB (chosen because of relational data we need to store) and create SQL file that generates scheme
- Finished V1 of defined endpoints
   - Entities
   - Repositories
   - Services
   - Configuration
   - Delegate
- Added relevant tests
- In case that we ever need authentication we would use oAuth however because our app currently need no auth, we skipped this step

I also planned the CI/CD-Workflow to look something like this: test > build image > push to ghcr > connect with ssh to server > deploy new images to VPS (with DB persisted)

## 1.1.2026+ (Stephan)
- Deployment of Micro Services to VPS with mock data via automatic workflow that runs on main
   - `recipe-finder`: http://83.228.192.104:18081/
   - `store-items`: http://83.228.192.104:18083/
   - `store-checkout`: http://83.228.192.104:18082/
- Automatically init data in database on deployment
- Micro Service recipe-finder finished
     - Start the App with `SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run` locally

## 09.01.2026 (Edgar)
- Implemented endpoints in the `items-store-microservice` module
- Implemented endpoints in the `checkout-store-microservice` module
- The structure for those was adapted from the already pre-defined `recipe-finder-microservice`
- Fixed pipeline so the deployment wouldn't be hung up on tests
- Each microservice can now be started with `SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run` seperately or in combination when run from the parent folder. 

### Endpoints for `items-store-microservice`
- GET (`/items/{id}`) for getting items by ID
- GET (`/items/by-ids`) for gettings all items
- POST (`/items`) for creating items out of ingrediants and posting them into checkout
- POST (`/items/import`) for adding completely new items. Completely unnecessary, but done regardless
- PUT (`/items/{id}`) for editing items
- DELETE (`/items/{id}`) for deleting items

### Endpoints for `checkout-store-microservice`
- GET (`/checkout`) for health check
- GET (`/checkout/preview`) to preview items in checkout
- POST (`/checkout`) to accept cart and send order. Nothing really happens from this point on, since we won't actually order these items

## 15.01.2026 (Edgar)
- Made small datatype fixes to `checkout-store-microservice`
- Fixed small issues in `items-store-microservice`