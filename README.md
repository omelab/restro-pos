# Restaurant Pos with Realtime Notification with Socket.IO

Here’s a ready-to-use project structure and code snippets for each part.

## Project Structure

```bash
restaurant-app/
├─ backend/              # NestJS backend
│  ├─ src/
│  │  ├─ app.module.ts
│  │  ├─ main.ts
│  │  ├─ orders/
│  │  │   ├─ order.entity.ts
│  │  │   ├─ order-token.entity.ts
│  │  │   ├─ order.service.ts
│  │  │   ├─ order.module.ts
│  │  ├─ gateways/
│  │  │   └─ notification.gateway.ts
│  │  ├─ database/
│  │  │   └─ datasource.ts
│  ├─ package.json
├─ frontend/             # Next.js frontend
│  ├─ pages/
│  │   ├─ index.tsx
│  ├─ hooks/
│  │   └─ useKitchenSocket.ts
│  ├─ package.json
├─ README.md

```

## Backend Setup (NestJS)

```bash
npm i -g @nestjs/cli
nest new restaurant-pos-backend
cd restaurant-pos-backend

npm install --save @nestjs/typeorm typeorm mysql2
npm install --save @nestjs/websockets @nestjs/platform-socket.io socket.io
```

a) backend/package.json

```json
{
  "name": "restaurant-backend",
  "version": "1.0.0",
  "dependencies": {
    "@nestjs/common": "^10.0.0",
    "@nestjs/core": "^10.0.0",
    "@nestjs/platform-socket.io": "^10.0.0",
    "@nestjs/typeorm": "^10.0.0",
    "reflect-metadata": "^0.1.13",
    "rxjs": "^7.0.0",
    "socket.io": "^4.0.0",
    "typeorm": "^0.3.18",
    "mysql2": "^3.0.0"
  }
}
```

b) backend/src/main.ts

```ts
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.enableCors();
  await app.listen(3000);
  console.log("Backend running on http://localhost:3000");
}
bootstrap();
```

c) backend/src/app.module.ts

```ts
import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";
import { OrderModule } from "./orders/order.module";
import { NotificationGateway } from "./gateways/notification.gateway";

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: "mysql",
      host: "localhost",
      port: 3306,
      username: "root",
      password: "",
      database: "restaurant_db",
      entities: [__dirname + "/**/*.entity{.ts,.js}"],
      synchronize: true,
    }),
    OrderModule,
  ],
  providers: [NotificationGateway],
})
export class AppModule {}
```

d) backend/src/orders/order.entity.ts

```ts
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from "typeorm";
import { OrderToken } from "./order-token.entity";

@Entity()
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  waiter_id: number;

  @Column()
  order_type: string; // DINE_IN, TAKE_AWAY

  @OneToMany(() => OrderToken, (token) => token.order)
  tokens: OrderToken[];
}
```

e) backend/src/orders/order-token.entity.ts

```ts
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  ManyToOne,
  JoinColumn,
} from "typeorm";
import { Order } from "./order.entity";

@Entity()
export class OrderToken {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  order_id: number;

  @Column()
  token_number: string;

  @ManyToOne(() => Order, (order) => order.tokens)
  @JoinColumn({ name: "order_id" })
  order: Order;
}
```

f) backend/src/gateways/notification.gateway.ts

```ts
import { WebSocketGateway, WebSocketServer } from "@nestjs/websockets";
import { Server } from "socket.io";

@WebSocketGateway({
  cors: { origin: "*" },
})
export class NotificationGateway {
  @WebSocketServer()
  server: Server;

  notifyKitchen(kitchenId: number, payload: any) {
    this.server.to(`kitchen_${kitchenId}`).emit("NEW_KOT", payload);
  }

  notifyWaiter(waiterId: number, payload: any) {
    this.server.to(`waiter_${waiterId}`).emit("NEW_KOT", payload);
  }

  notifyCounter(payload: any) {
    this.server.to("counter_dashboard").emit("NEW_KOT", payload);
  }
}
```

g) backend/src/orders/order.service.ts

```ts
import { Injectable } from "@nestjs/common";
import { DataSource } from "typeorm";
import { Order } from "./order.entity";
import { OrderToken } from "./order-token.entity";
import { NotificationGateway } from "../gateways/notification.gateway";

@Injectable()
export class OrderService {
  constructor(
    private dataSource: DataSource,
    private readonly notificationGateway: NotificationGateway
  ) {}

  async createOrder(orderData: any): Promise<Order> {
    return this.dataSource.transaction(async (manager) => {
      const order = manager.create(Order, orderData);
      await manager.save(order);

      const tokenNumber = `KOT-${Date.now()}`;
      const token = manager.create(OrderToken, {
        order_id: order.id,
        token_number: tokenNumber,
      });
      await manager.save(token);

      // Notify Kitchen
      if (orderData.kitchen_id) {
        this.notificationGateway.notifyKitchen(orderData.kitchen_id, {
          tokenNumber,
          orderId: order.id,
          items: orderData.items,
        });
      }

      // Notify Waiter
      if (order.waiter_id) {
        this.notificationGateway.notifyWaiter(order.waiter_id, {
          tokenNumber,
          orderId: order.id,
        });
      }

      // Notify Counter
      this.notificationGateway.notifyCounter({
        tokenNumber,
        orderId: order.id,
      });

      return order;
    });
  }
}
```

H) We can use socket on `backend/src/orders/order.controller.ts` if we use it on service, no need to use on controller.

```ts
import { Controller, Post, Body } from "@nestjs/common";
import { OrdersService } from "./orders.service";
import { SocketGateway } from "../socket/socket.gateway";
@Controller("orders")
export class OrdersController {
  constructor(
    private readonly ordersService: OrdersService,
    private readonly socketGateway: SocketGateway
  ) {}
  @Post()
  async placeOrder(
    @Body() orderDto: { tableId: number; waiterId: number; items: any[] }
  ) {
    const { order, kot } = await this.ordersService.placeOrder(orderDto);
    // Notify kitchen, counter, waiter via socket.io
    this.socketGateway.server.emit("newOrder", { order, kot });
    return { order, kot };
  }
}
```

I) backend/src/orders/order.module.ts

```ts
import { Module } from "@nestjs/common";
import { TypeOrmModule } from "@nestjs/typeorm";
import { Order } from "./order.entity";
import { OrderToken } from "./order-token.entity";
import { OrderService } from "./order.service";
import { NotificationGateway } from "../gateways/notification.gateway";

@Module({
  imports: [TypeOrmModule.forFeature([Order, OrderToken])],
  providers: [OrderService, NotificationGateway],
  exports: [OrderService],
})
export class OrderModule {}
```

## Frontend Setup (Next.js)

```bash
npx create-next-app restaurant-pos-frontend
cd restaurant-pos-frontend
npm install socket.io-client
```

a) frontend/package.json

```json
{
  "name": "restaurant-frontend",
  "version": "1.0.0",
  "dependencies": {
    "next": "13.0.0",
    "react": "18.0.0",
    "react-dom": "18.0.0",
    "socket.io-client": "^4.0.0"
  },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

b) frontend/hooks/useKitchenSocket.ts

```ts
import { useEffect, useState } from "react";
import { io, Socket } from "socket.io-client";

let socket: Socket;

export default function useKitchenSocket(kitchenId: number) {
  const [orders, setOrders] = useState<any[]>([]);

  useEffect(() => {
    socket = io("http://localhost:3000", { query: { kitchenId } });

    socket.on("connect", () => console.log("Connected to socket server"));

    socket.on("NEW_KOT", (data) => {
      setOrders((prev) => [...prev, data]);
    });

    return () => {
      socket.disconnect();
    };
  }, [kitchenId]);

  return orders;
}
```

c) frontend/pages/index.tsx

```ts
import useKitchenSocket from "../hooks/useKitchenSocket";

export default function KitchenDashboard() {
  const kitchenId = 1; // Example kitchen ID
  const orders = useKitchenSocket(kitchenId);

  return (
    <div>
      <h1>Kitchen Dashboard</h1>
      <ul>
        {orders.map((order) => (
          <li key={order.tokenNumber}>
            Token: {order.tokenNumber}, Order ID: {order.orderId}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

#### Note:

    - Waiter creates a dine-in order via NestJS API.
    - Backend creates Order + Token inside a transaction.
    - Immediately after token creation, backend emits notifications to:
        - Kitchen (kitchen_{kitchenId})
        - Waiter (waiter_{waiterId})
        - Counter (counter_dashboard)
    - Next.js frontend dashboards receive NEW_KOT events in real-time.

## Sub Module Repository

**Step 1: Initialize the Parent Repository**
First, navigate to your parent folder and initialize it as a new Git repository.

```bash
cd restaurant
git init
```

**Step 2: Initialize and Commit the Submodules**

Next, you need to ensure that your backend and frontend folders are also their own Git repositories and have at least one commit. This is crucial because a submodule points to a specific commit in another repository.

**1. Initialize and commit the backend repository:**

```bash
cd backend
git init
git add .
git commit -m "Initial commit for the backend project"
```

**Initialize and commit the frontend repository:**

```bash
cd ../frontend
git init
git add .
git commit -m "Initial commit for the frontend project"
```

**Step 3: Add the Folders as Submodules to the Parent Repo**
Now, go back to the parent restaurant directory and add the backend and frontend folders as submodules.

```bash
cd ..
git submodule add ./backend
git submodule add ./frontend
```

The `git submodule add` command does three things:

- It adds the specified repository as a submodule.
- It creates a .gitmodules file at the root of your parent repository.
- It stages the submodule's files for a commit in the parent repository.

**Step 4: Commit the Submodules to the Parent Repo**

Finally, commit the submodule changes in the parent repository.

```bash
git add .
git commit -m "Added backend and frontend as submodules"
```

After this, your parent restaurant repository will track the backend and frontend repositories as submodules. You can now push your changes to a remote repository if you have one set up.

### Summary of Commands

Here's the complete command sequence for clarity:

```bash
# In the parent 'rasturent' directory
git init

# Inside the 'backend' directory
cd backend
git init
git add .
git commit -m "Initial backend commit"

# Inside the 'frontend' directory
cd ../frontend
git init
git add .
git commit -m "Initial frontend commit"

# Back in the parent 'restaurant' directory
cd ..
git submodule add ./backend
git submodule add ./frontend
git add .
git commit -m "Added backend and frontend as submodules"
```
