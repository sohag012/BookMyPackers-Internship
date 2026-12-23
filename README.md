{
  "name": "prowider-lead-platform",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "prisma generate && next build",
    "start": "next start",
    "lint": "next lint",
    "db:push": "prisma db push",
    "db:seed": "tsx prisma/seed.ts",
    "postinstall": "prisma generate"
  },
  "dependencies": {
    "@prisma/client": "^6.19.0",
    "next": "^15.5.0",
    "react": "^19.1.0",
    "react-dom": "^19.1.0",
    "zod": "^4.1.0"
  },
  "devDependencies": {
    "@types/node": "^22.15.0",
    "@types/react": "^19.1.0",
    "@types/react-dom": "^19.1.0",
    "prisma": "^6.19.0",
    "tsx": "^4.20.0",
    "typescript": "^5.8.0"
  }
}


DATABASE_URL="postgresql://postgres:password@localhost:5432/prowider?schema=public"

WEBHOOK_SECRET="replace-with-a-long-random-secret"

ADMIN_TEST_TOKEN="replace-with-a-long-random-token"

NEXT_PUBLIC_APP_URL="http://localhost:3000"


import type { NextConfig } from 'next';

const nextConfig: NextConfig = {};

export default nextConfig;


{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts"
  ],
  "exclude": ["node_modules"]
}


generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url = env("DATABASE_URL")
}

model Service {
  id        Int               @id
  name      String            @unique
  providers ProviderService[]
  leads     Lead[]
}

model Provider {
  id                Int               @id @default(autoincrement())
  name              String
  active            Boolean           @default(true)
  monthlyQuota      Int               @default(10)
  subscriptionActive Boolean          @default(true)
  services          ProviderService[]
  assignments       LeadAssignment[]
  rotationCursor    Int               @default(0)
  createdAt         DateTime          @default(now())
}

model ProviderService {
  providerId Int
  serviceId  Int

  provider Provider @relation(
    fields: [providerId],
    references: [id],
    onDelete: Cascade
  )

  service Service @relation(
    fields: [serviceId],
    references: [id],
    onDelete: Cascade
  )

  @@id([providerId, serviceId])
}

model Lead {
  id            String   @id @default(cuid())
  customerName  String
  mobile        String
  city          String
  description   String
  serviceId     Int
  service       Service  @relation(
    fields: [serviceId],
    references: [id]
  )
  status        String   @default("RECEIVED")
  pendingReason String?
  createdAt     DateTime @default(now())

  assignments LeadAssignment[]

  @@unique([mobile, serviceId])
  @@index([createdAt])
}

model LeadAssignment {
  id                 String   @id @default(cuid())
  leadId             String
  providerId         Int
  receivedAt         DateTime @default(now())
  notificationStatus String   @default("PENDING")
  notificationError  String?

  lead Lead @relation(
    fields: [leadId],
    references: [id],
    onDelete: Cascade
  )

  provider Provider @relation(
    fields: [providerId],
    references: [id]
  )

  @@unique([leadId, providerId])
  @@index([providerId, receivedAt])
}

model Payment {
  id         String   @id @default(cuid())
  providerId Int
  status     String   @default("PENDING")
  amount     Int      @default(999)
  createdAt  DateTime @default(now())

  events PaymentEvent[]
}

model PaymentEvent {
  id          String   @id
  paymentId   String
  status      String
  payload     Json
  processedAt DateTime @default(now())

  payment Payment @relation(
    fields: [paymentId],
    references: [id]
  )
}

model AllocationLock {
  id        Int      @id @default(1)
  updatedAt DateTime @updatedAt
}

model Rotation {
  serviceId Int @id
  cursor    Int @default(0)
}

import { PrismaClient } from '@prisma/client';

const db = new PrismaClient();

async function main() {

  for (const [id, name] of [
    [1, 'Service 1'],
    [2, 'Service 2'],
    [3, 'Service 3']
  ] as const) {

    await db.service.upsert({
      where: { id },
      create: { id, name },
      update: { name }
    });
  }

  for (let id = 1; id <= 8; id++) {

    const serviceIds =
      id <= 4 ? [1, 3] : [2, 3];

    await db.provider.upsert({
      where: { id },

      create: {
        id,
        name: `Provider ${id}`,
        monthlyQuota: 10,
        active: true,
        subscriptionActive: true,

        services: {
          create: serviceIds.map(serviceId => ({
            serviceId
          }))
        }
      },

      update: {
        name: `Provider ${id}`,
        monthlyQuota: 10
      }
    });
  }

  for (const serviceId of [1, 2, 3]) {

    await db.rotation.upsert({
      where: { serviceId },

      create: {
        serviceId,
        cursor: 0
      },

      update: {}
    });
  }
}

main().finally(() => db.$disconnect());


import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as {
  prisma?: PrismaClient;
};

export const prisma =
  globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}


type Listener = (event: string) => void;

const listeners = new Set<Listener>();

export function publish(event: string) {
  for (const listener of listeners) {
    listener(event);
  }
}

export function subscribe(listener: Listener) {
  listeners.add(listener);

  return () => listeners.delete(listener);
}


import {
  createHmac,
  timingSafeEqual
} from 'crypto';

export function signPayload(raw: string) {

  return createHmac(
    'sha256',
    process.env.WEBHOOK_SECRET || 'dev-only-secret'
  )
    .update(raw)
    .digest('hex');
}

export function validSignature(
  raw: string,
  signature: string
) {

  const expected = Buffer.from(signPayload(raw));

  let supplied: Buffer;

  try {
    supplied = Buffer.from(signature, 'hex');
  } catch {
    return false;
  }

  return (
    expected.length === supplied.length &&
    timingSafeEqual(expected, supplied)
  );
}

export function isAdmin(request: Request) {

  const token = request.headers.get('x-admin-token');

  return (
    !!process.env.ADMIN_TEST_TOKEN &&
    token === process.env.ADMIN_TEST_TOKEN
  );
}


import { Prisma } from '@prisma/client';
import { prisma } from './prisma';

export async function allocateLead(
  leadId: string,
  serviceId: number
) {

  return prisma.$transaction(
    async tx => {

      await tx.$executeRaw`
        SELECT pg_advisory_xact_lock(741852963)
      `;

      const lead = await tx.lead.findUniqueOrThrow({
        where: { id: leadId }
      });

      const all = await tx.provider.findMany({

        where: {
          active: true,
          subscriptionActive: true,

          services: {
            some: { serviceId }
          }
        },

        include: {
          assignments: {
            where: {
              receivedAt: {
                gte: new Date(
                  new Date().getFullYear(),
                  new Date().getMonth(),
                  1
                )
              }
            }
          }
        }
      });

      const count = (p: typeof all[number]) =>
        p.assignments.length;

      let mandatory: number[] = [];
      let pool: number[] = [];

      if (serviceId === 1) {
        mandatory = [1];
        pool = [2, 3, 4];

      } else if (serviceId === 2) {
        mandatory = [5];
        pool = [6, 7, 8];

      } else {
        mandatory = [1, 4];
        pool = [2, 3, 5, 6, 7, 8];
      }

      const byId = new Map(
        all.map(p => [p.id, p])
      );

      const missing = mandatory.filter(id =>
        !byId.has(id) ||
        count(byId.get(id)!) >=
        byId.get(id)!.monthlyQuota
      );

      if (missing.length) {

        await tx.lead.update({
          where: { id: leadId },

          data: {
            status: 'PENDING_ALLOCATION',

            pendingReason:
              `Mandatory provider unavailable or quota exhausted: ${missing.join(', ')}`
          }
        });

        return {
          status: 'PENDING_ALLOCATION',
          assigned: [] as number[]
        };
      }

      const selected = [...mandatory];

      const candidates = pool
        .map(id => byId.get(id))
        .filter(
          (p): p is NonNullable<typeof p> =>
            !!p && count(p) < p.monthlyQuota
        );

      if (
        candidates.length <
        3 - mandatory.length
      ) {

        await tx.lead.update({
          where: { id: leadId },

          data: {
            status: 'PENDING_ALLOCATION',

            pendingReason:
              'Not enough active eligible providers with remaining monthly quota'
          }
        });

        return {
          status: 'PENDING_ALLOCATION',
          assigned: [] as number[]
        };
      }

      const cursorRow = await tx.rotation.upsert({

        where: { serviceId },

        create: {
          serviceId,
          cursor: 0
        },

        update: {}
      });

      const cursor = cursorRow.cursor;

      const ordered = [
        ...pool.slice(cursor % pool.length),
        ...pool.slice(0, cursor % pool.length)
      ];

      const chosen = ordered
        .filter(id =>
          candidates.some(p => p.id === id)
        )
        .slice(0, 3 - mandatory.length);

      selected.push(...chosen);

      for (const id of selected) {

        await tx.leadAssignment.create({

          data: {
            leadId,
            providerId: id,
            notificationStatus: 'PENDING'
          }
        });
      }

      await tx.lead.update({

        where: { id: leadId },

        data: {
          status: 'ALLOCATED',
          pendingReason: null
        }
      });

      await tx.rotation.update({

        where: { serviceId },

        data: {
          cursor: (cursor + 1) % pool.length
        }
      });

      return {
        status: 'ALLOCATED',
        assigned: selected
      };

    },

    {
      isolationLevel:
        Prisma.TransactionIsolationLevel.Serializable,

      timeout: 15000
    }
  );
}

import { NextResponse } from 'next/server';
import { z } from 'zod';
import { prisma } from '@/lib/prisma';
import { allocateLead } from '@/lib/allocate';
import { publish } from '@/lib/events';

const schema = z.object({
  customerName: z.string().trim().min(2).max(100),
  mobile: z.string().regex(/^[6-9]\d{9}$/),
  city: z.string().trim().min(2).max(100),
  serviceId: z.coerce.number().int().min(1).max(3),
  description: z.string().trim().min(5).max(2000)
});

export async function POST(req: Request) {
  try {
    const data = schema.parse(await req.json());

    const lead = await prisma.lead.create({
      data: {
        ...data,
        status: 'RECEIVED'
      }
    });

    const allocation = await allocateLead(
      lead.id,
      data.serviceId
    );

    publish('lead-updated');

    return NextResponse.json(
      {
        leadId: lead.id,
        ...allocation
      },
      { status: 201 }
    );

  } catch (e: any) {

    if (e?.code === 'P2002') {
      return NextResponse.json(
        {
          error: 'This mobile number has already submitted an enquiry for this service.'
        },
        { status: 409 }
      );
    }

    if (e?.name === 'ZodError') {
      return NextResponse.json(
        {
          error: 'Please check all fields.',
          details: e.issues
        },
        { status: 400 }
      );
    }

    console.error(e);

    return NextResponse.json(
      { error: 'Unable to submit enquiry.' },
      { status: 500 }
    );
  }
}


import { subscribe } from '@/lib/events';

export const dynamic = 'force-dynamic';

export async function GET() {

  const stream = new ReadableStream({

    start(controller) {

      const enc = new TextEncoder();

      controller.enqueue(
        enc.encode(
          'event: ready\ndata: connected\n\n'
        )
      );

      const off = subscribe(event => {

        try {
          controller.enqueue(
            enc.encode(
              `event: ${event}\ndata: update\n\n`
            )
          );
        } catch {
          off();
        }

      });

      const heartbeat = setInterval(() => {

        try {
          controller.enqueue(
            enc.encode(': ping\n\n')
          );

        } catch {
          clearInterval(heartbeat);
          off();
        }

      }, 20000);
    }
  });

  return new Response(stream, {

    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache, no-transform',
      'Connection': 'keep-alive'
    }

  });
}


import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { z } from 'zod';

export async function POST(req: Request) {

  try {

    const { providerId } = z.object({

      providerId: z.number().int().positive()

    }).parse(await req.json());

    const provider = await prisma.provider.findUnique({
      where: { id: providerId }
    });

    if (!provider) {

      return NextResponse.json(
        { error: 'Provider not found' },
        { status: 404 }
      );
    }

    const payment = await prisma.payment.create({

      data: {
        providerId,
        status: 'PENDING',
        amount: 999
      }

    });

    return NextResponse.json({

      paymentId: payment.id,
      status: payment.status,
      amount: payment.amount

    }, { status: 201 });

  } catch {

    return NextResponse.json(
      { error: 'Invalid request' },
      { status: 400 }
    );
  }
}

import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { validSignature } from '@/lib/security';

export async function POST(req: Request) {

  const raw = await req.text();

  const signature =
    req.headers.get('x-webhook-signature') || '';

  if (!validSignature(raw, signature)) {

    return NextResponse.json(
      { error: 'Invalid webhook signature' },
      { status: 401 }
    );
  }

  let body: any;

  try {
    body = JSON.parse(raw);
  } catch {

    return NextResponse.json(
      { error: 'Invalid JSON' },
      { status: 400 }
    );
  }

  const { eventId, paymentId, status } = body;

  if (
    typeof eventId !== 'string' ||
    typeof paymentId !== 'string' ||
    !['SUCCESS', 'FAILED'].includes(status)
  ) {

    return NextResponse.json(
      { error: 'Invalid event payload' },
      { status: 400 }
    );
  }

  try {

    return await prisma.$transaction(

      async tx => {

        const payment = await tx.payment.findUnique({
          where: { id: paymentId }
        });

        if (!payment) {

          return NextResponse.json(
            { error: 'Payment not found' },
            { status: 404 }
          );
        }

        const exists = await tx.paymentEvent.findUnique({
          where: { id: eventId }
        });

        if (exists) {

          return NextResponse.json({
            message: 'Duplicate event ignored',
            duplicate: true
          });
        }

        await tx.paymentEvent.create({

          data: {
            id: eventId,
            paymentId,
            status,
            payload: body
          }

        });

        await tx.payment.update({

          where: { id: paymentId },

          data: { status }

        });

        if (status === 'SUCCESS') {

          await tx.provider.update({

            where: {
              id: payment.providerId
            },

            data: {
              subscriptionActive: true,
              monthlyQuota: 10
            }

          });
        }

        return NextResponse.json({

          message: `Payment ${status.toLowerCase()} recorded`,
          status

        });

      },

      {
        isolationLevel: 'Serializable'
      }

    );

  } catch (e: any) {

    if (e?.code === 'P2002') {

      return NextResponse.json({
        message: 'Duplicate event ignored',
        duplicate: true
      });
    }

    console.error(e);

    return NextResponse.json(
      { error: 'Webhook processing failed' },
      { status: 500 }
    );
  }
}




# BookMyPackers-Internship
Internship task submission 
